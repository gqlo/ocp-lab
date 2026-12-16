# CDI import to an LVMS Block volume fails with `Invalid argument` on a 4K-sector disk

## Lesson (short)

On a disk with **4096-byte logical sectors**, `qemu-img convert` can send a zero-fill request that is not a multiple of 4096. The kernel rejects it with `EINVAL` and the CDI import retries forever.

## Symptoms

- DataVolume stays in `ImportInProgress` and `RESTARTS` keeps climbing.
- Progress reaches about 100%, then starts again from zero.
- Importer log:

  ```text
  Running qemu-img with args: [convert -t writeback -p -O raw /scratch/tmpimage /dev/cdi-block-volume]
  qemu-img: error while writing at byte 6001197056: Invalid argument
  ```

- The same image URL imports successfully to Ceph RBD.

The progress shown on the DataVolume covers only the **download into scratch space**. The convert step that fails runs after it, so this can look like a failure in the last 0.1%.

## Check

Read the previous importer attempt:

```bash
oc logs -n <ns> <importer-pod> --previous | grep -E 'Running qemu-img|error while writing'
```

Check the sector size on the node that holds the volume:

```bash
oc debug node/<node> -- chroot /host lsblk -o NAME,TYPE,SIZE,LOG-SEC,PHY-SEC
```

`LOG-SEC 4096` on the disk behind the LVM volume group matches this note. LVM volumes inherit it from the disk.

## Root cause

System calls traced from the real importer binary (`virt-cdi-importer`, `qemu-kvm-10.1.0-17.el9_8.5`) on a temporary LVMS volume:

```text
ioctl(/dev/cdi-block-volume, BLKZEROOUT, [8010330112, 3584]) = -1 EINVAL
fallocate(/dev/cdi-block-volume, FALLOC_FL_KEEP_SIZE|FALLOC_FL_PUNCH_HOLE, 8010330112, 3584) = -1 EINVAL
qemu-img: error while writing at byte 5862850560: Invalid argument
```

1. The image has a very long empty region.
2. `qemu-img` splits zeroing it into pieces of at most 2 GiB minus 512 bytes (2147483136).
3. That limit is a multiple of 512 but not of 4096, so a 3584-byte fragment is left:
   `5862850560 + 2147483136 - 3584 = 8010330112`.
4. A 512-byte-sector device (Ceph RBD) can accept the fragment. A 4096-byte-sector device cannot.

Step 2 is inferred from the arithmetic of the traced offsets, not from reading the QEMU source.

### Not fully explained

- The traced run failed at byte 5862850560, the live import at 6001197056. The cause of the difference was not traced.
- A first test with `qemu-kvm-10.1.0-28.el9` and a differently prepared scratch file (`cp --sparse=always`) **succeeded**. It is unknown whether the build or the file layout mattered, so
  do not assume an upgrade fixes it.

## Recovery

There are two options. Rewriting the image keeps `volumeMode: Block`.

### Option 1: rewrite the image without zero regions

`qemu-img convert -c -S 0` turns off zero detection, so empty space is stored as compressed data. The import then writes it as ordinary data and has no long region to zero, which is the step that fails.

`-c` alone is **not** enough: it keeps the empty space as zero regions. Checked with `qemu-img` 11.1.3 on a 4 GiB test image holding 20 MiB of data:

| Options | Zero regions in the output |
|---------|----------------------------|
| `-c` | 3.98 GiB |
| `-c -S 0` | 0 GiB |

1. Export the VM's root disk. Run as your own user, not with `sudo` (root has no cluster login), in a directory you can write to with about 20 GiB free. The script stops the VM.

   ```bash
   cd <image-directory>
   ~/work/vstorm/cluster-tools/vm/vm-export <vm-name> <namespace>
   ```

2. Check what was downloaded. Despite the `.qcow2` name, it is normally a gzipped raw disk.

   ```bash
   src=<vm-name>-<date>.qcow2
   file "$src"
   ```

3. Unpack it to a sparse raw file. Skip this if `file` already reports a QCOW2 image, and use `-f qcow2 "$src"` as the input in the next step.

   ```bash
   zcat "$src" | cp --sparse=always /dev/stdin disk.raw
   ```

4. Convert with compression and zero detection off. This reads and compresses the whole virtual disk, so it takes a while.

   ```bash
   qemu-img convert -p -f raw -O qcow2 -c -S 0 disk.raw <name>-compressed.qcow2
   ```

5. Check that no zero regions are left. The command should print `0`.

   ```bash
   qemu-img map --output=json <name>-compressed.qcow2 | grep -c '"zero": true'
   ```

6. Put the file on the image server, then delete the failing DataVolume and import again from the new URL. With vstorm:

   ```bash
   vstorm --dv-url=http://<image-server>/<path>/<name>-compressed.qcow2 ...
   ```

7. Delete `disk.raw` and the downloaded file once the import succeeds.

### Option 2: use Filesystem volume mode

> **Not yet verified:** this follows from the root cause but has not been run.

Use `volumeMode: Filesystem`, so the disk is a file on XFS and zeroing it has no sector-alignment limit.

1. Delete only the failing DataVolume:

   ```bash
   oc delete dv <name> -n <ns>
   ```

2. Recreate it with `volumeMode: Filesystem` and a PVC larger than the image's virtual size, to leave room for filesystem overhead (40Gi for a 32Gi image).

   With [vstorm](https://github.com/gqlo/vstorm):

   ```bash
   --volume-mode=Filesystem --storage-size=40Gi
   ```

If Block mode is required and the image cannot be rewritten, the volume group needs to be on a disk with 512-byte logical sectors.

## Compress a qcow2 image

For a qcow2 image you already have, such as an image built for upload:

```bash
# compress, with no zero regions left in the output
qemu-img convert -p -f qcow2 -O qcow2 -c -S 0 <input>.qcow2 <name>-compressed.qcow2

# should print 0
qemu-img map --output=json <name>-compressed.qcow2 | grep -c '"zero": true'

# should report that the images are identical
qemu-img compare <input>.qcow2 <name>-compressed.qcow2

# file size and virtual size
qemu-img info <name>-compressed.qcow2
```

- Shut down any VM that uses the input image first.
- The output is a new file, so keep room for both.
- For a disk exported with `vm-export`, follow [Option 1](#option-1-rewrite-the-image-without-zero-regions) instead: the download is normally a gzipped raw disk.

## Related

- [CDI DataSource clone vs HTTP import](../../labs/storage/cdi-datasource-vs-http-import.md)
