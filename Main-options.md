## Modes

**--compare**  **-c**  
<ul>Calculate the filesize of each image format by converting a small sample of files in the archive, then displays a disk usage summary for each format. Safe as it does not save anything.</ul>

**--assist**  **-a**  
<ul>Same as <b>--compare</b>, except it then asks you which format to repack the archive with.</ul>

**--auto**  **-A**  
<ul>Same as <b>--compare</b>, except it automatically picks the best/smallest format to repack the archive with.</ul> 

<ul>Most of the time this will be a <a href="#note-about-webp">.webp</a>. If you wish to exclude this format, you can add <b>--nowebp</b>.</ul>

**--join**  **-J**   *file1, file2 [, file3, file4, etc]*  
<ul>Concatenate files. Append the contents of files to the leftmost file, in the order they appear.</ul>

<ul><b>Note:</b> to ensure chapters are properly shown in the table of contents when converting to <b>--epub</b>, it is recommended to join all files at once (in a single command), instead of one at a time.</ul>

## Reading/Writing

**--nowrite**  **-nw**  
<ul>Dry run. The repacked archive isn't saved at the end, making other options completely safe.</ul>

**--overwrite**  **-O**  
<ul>Overwrite original archive. Specifically, it will be converted to a valid .cbz structure, meaning that non-image files will be discarded. Make sure you understand what this means before using this.</ul>

**--noprev**  
<ul>Ignore files previously repacked by this program. Recommended when using file pattern globbing (*), specially with <b>--join</b>.</ul>

## Performance

**--processes** *1 - 32*  
default: Core count - 1 (close to 100% utilization)  
<ul>Max number of processes to spawn. This will only improve performance if your CPU has cores to spare (it's not magic!).</ul>

<ul><b>Warning:</b> May choke lower end systems, set this to 2 or 4 if you're experiencing high memory usage.</ul>

**--sequential**  
<ul>Disable multiprocessing altogether. Use this only if you're still experiencing memory issues, or for debugging.</ul>

## Other

**--verbose**  **-v**  
<ul>More progress messages. Can be repeated (-vv) for debug output.</ul>

**--silent**  **-s**  
<ul>No progress messages.</ul>

**--config**  
<ul>Print current settings</ul>

**--version**  
<ul>Print current version and exit.</ul>