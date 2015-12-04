### The Filesystem
Create, access, and modify a key encrypted LSB steganography filesystem in user space using a directory of PNG images.  Filesystem state is only preserved after safely closing the filesystem via unmount or Ctrl+C.  A filesystem may only use images with the same dimensions as the root image provided.
A filesystem requires a name, key, root image, and storage images.  To access a filesystem the correct key, filesystem name, and root image must be given.  All data is XOR'd with the SHA512 hash of the key as it is read and written from the images.  The root image stores the filesystem name, consumed and total space, image and file count, image hashs, and file meta data.  All images added to the filesystem while formatting or expanding are found in the same directory as the root image.
Formatting a filesystem wipes each available least significant bit in the images provided, similarly removing a file wipes its data and shifts the filesystem if there is a hole.  All files in the filesystem have permissions of 644 and cannot be edited, but can be read, renamed, deleted, and copied.

### Format Filesystem
The command invoked to format a filesystem takes the path of the root image as its only argument. Once the directory has been checked for each valid PNG image of the same dimensions of the root image the user will be prompted for a drive name and encryption key for the volume.  Each image will have its least significant bit cleared and be added to the array of images the filesystem contains.  Using the number of valid storage images added and the dimensions of the root image, the drive capacity is calculated.

### Expand Filesystem
The command invoked to expand an existing filesystem takes the path of the root image as its only argument.  The existing filesystem is read in to memory and the directory containing the root image is scanned for additional valid images not already included in the filesystem.  Each new valid image found is appended to the filesystem as an additional storage image.

### Mount Filesystem
The command invoked to mount a filesystem takes the path to the root image as its only argument.  If the root image, encryption key, and drive name provided are valid the filesystem will be read in to memory and mounted.  .
