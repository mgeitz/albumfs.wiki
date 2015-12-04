![control flow](http://i.imgur.com/YS8VkPM.png)

### Initializing the Application
Once the application is invoked, its arguments are parsed for either the mount, format, expand, help, and debug options.  The user is prompted to input the drive name, which is appended with the .afs extension.  The user is then prompted to input the encryption key which may be up to 4096 characters long.  The encryption key input is hashed using the SHA512 hashing function.   

### Mounting and Expanding the Filesystem
If the filesystem is being mounted or expanded, the root image is read into memory.  The root image stores the filesystem name, consumed and total space, image and file count, image MD5 sums, and file meta data.  As each image MD5 sum is read into memory, each item in the directory containing the root image has its MD5 sum calculated and compared until the correct image is found and loaded.  
If the filesystem is being expanded, the directory containing the root image is scanned further for additional valid images not in the filesystem, clears their least significant bits, and appends them to the filesystem.  

### Formatting the Filesystem
If the filesystem is being formatted, the directory containing the root image is scanned for additional valid images which have the same width and height dimensions as the root image.  As each valid image is found it is appended to the filesystem, has each least significant bit cleared, and is read into memory.  Once each image has been read and cleared, filesystem statistics such as capacity, consumed, and image count are saved and the filesystem is mounted.
Once the filesystem has been read into memory, fuse is launched with the necessary operations to access and modify the filesystem

### Creating and Modifying Files in the Filesystem
When creating a file, nothing is written to an image location, only the file data structure is modified.  Similarly, renaming a file will only write to the file data structure and not to image data.  When reading or writing a file the file is first looked up by its path to return the files location in the filesystem files array.  Using the files location, its offset and size can be read and passed to the readBytes or writeBytes method which invoke readByte or writeByte for each byte being read or written.  
The readByte and writeByte methods take the offset passed in to determine the image, row, pixel, and r, g, or b to tell readBit or writeBit where to write to.  The readByte and writeByte methods XOR all data being read or written with the encryption key. (see Appendix 29)

### Deleting Files in the Filesystem
To minimize empty bytes XOR’ed with the encryption key, all empty space is maintained to contain only zeros.  If a file is removed from the filesystem and is the last file the space is occupied will be wiped.  If a file is removed from the filesystem and is not the last file added the file is removed, all newer files shifted to fill the space opened up wiped clear.

### Preserving Filesystem State
Once the volume has received the signal to unmount, by either the unmount command or ctrl+c, the filesystem state is preserved to later be read for mounting.  Each image data was written to is saved and its MD5 calculated.  
Filesystem meta data, image MD5 sums, and file meta data are written to the root image.  Once all filesystem information has been written the directory used by fuse is removed and the program exits.
