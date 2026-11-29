### Soft Link & Hard Link
**Softlink command -** ln -s <file_path> <softlink_file_name_to_make>
**Hardlink command -** ln <file_path> <softlink_file_name_to_make>

### The Difference
Softlink is deleted after the main file is deleted. softlink content changes when the original file is deleted.
hardlink shortcut persists after the main file is deleted

---
## Cut
```
```cut -b 1 file.txt
```
Cuts the 1st byte.
```
cut -b 1-4 file.text
```

Cuts the 1-4 bytes
