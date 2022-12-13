# General

### Modes

**--assist**  **-a**  
<ul>Calculate the filesize of each image format by converting a small sample of pages, then asks you which format to repack the archive with.</ul>

**--auto**  **-A**  
<ul>Same as <b>--assist</b>, except it automatically picks the best/smallest format to repack the archive with.</ul> 

<ul>Most of the time this will be a <a href="https://github.com/avalonv/reCBZ#note-about-webp">.webp</a>. If you wish to exclude this format, you can add <b>--nowebp</b>.</ul>

**--join**  **-J**   *file1, file2 [, file3, file4, etc]*  
<ul>Concatenate files. Append the contents of n files to the leftmost file, in the order they appear.</ul>

<ul><b>Note:</b> to ensure chapters are properly shown in the table of contents when converting to <b>--epub</b>, it is recommended to join all desired files at once (in a single command), instead of doing it one at a time.</ul>

### Reading/Writing

**--dry**  **-d**  
<ul>Dry run. The repacked archive isn't saved at the end, making other options completely safe.</ul>

**--overwrite**  **-O**  
<ul>Overwrite original archive. Specifically, it will delete the original file, and the new one will be converted to a valid .cbz structure, meaning that non-image files will be discarded.</ul>

**--force**  **-F**  
<ul>Write even if some files can't be opened or are invalid.</ul>

**--noprev**  
<ul>Ignore files previously repacked by this program. Recommended when using file pattern globbing (*), specially with <b>--join</b>.</ul>

# Archive

### Ebook profile
**--profile**, **-p**  *PROF*
<ul>See <a href='https://github.com/avalonv/reCBZ/wiki/Ebook-Profiles'>Ebook Profiles</a>. This is the recommended way of creating fixed-layout EPUB/MOBI files, which you most likely want.</ul> 
<ul>This will influence <b>--size</b>, and implies <b>--epub</b>. This can be overridden by explicitly setting <b>--cbz</b>.</ul>

### Output format

**--epub**  
<ul>Save archive as EPUB.</ul>

**--mobi**
<ul>Save archive as MOBI. Requires Kindlegen.</ul>

**--zip**  
<ul>Save archive as ZIP.</ul>
 
**--cbz**  
<ul>Save archive as CBZ. This is the default unless <b>--profile</b> is used.</ul>

~~**--unpack**~~ (TODO/Unimplemented)  
<ul>Extract archive contents to a folder</ul>

### Compression

**--compress**  
<ul>Attempt to further compress the archive after packing files. This will have a very negligible effect on file size, and is generally not recommended.</ul>

# Images

### Conversion
**--nowebp**  
<ul>Exclude WebP formats from <b>--assist</b> and <b>--auto</b>.</ul>

**--convert** **-c**  *format*  
default: same as source  
<ul>Format to convert images to. One of: <i>jpeg, png, webp</i> or <i>webpll</i> — png and webpll are <a href='https://en.wikipedia.org/wiki/Lossless_compression'>lossless</a>. Try <b>-c</b> to get an idea of how they compare, this will vary depending on the source format. Omitting this option will preserve the original format.</ul>

**--quality** *0 - 95*  
default: 80  
<ul>Image compression quality for lossy formats, will have a large impact on file size. Smaller values produce smaller files at the cost of visual quality. This option doesn't affect lossless formats.</ul>

<ul><b>Notes:</b>

<ul>Low values degrade image quality less in WebP than they do in JPEG. Similarly, grayscale images are less affected by this setting that color ones, so generally speaking, you can lower it even more when using <b>--convert webp</b> or <b>--bw</b> to save extra space.</ul>

<ul>Values higher than 95 will usually <b>increase</b> file size without actually improving quality, and are not recommended.</ul></ul>

**--size** *WidthxHeight*  
default: don't rescale  

<ul>Rescale images to the specified resolution, using Lanczos interpolation. Does its best to detect and preserve landscape images.</ul> 

<ul>Add <b>--noup</b> to disable upscaling, so images can only be downscaled (as long as they're greater than value).</ul>

<ul>Add <b>--nodown</b> to disable downscaling, so images can only be upscaled (as long as they're less than value).</ul>

<ul><b>Note:</b> this isn't magic. Please don't upscale a low quality source to upload to manga sites and claim yours is higher quality, because it isn't, and it will annoy people.</ul>

**--bw**  
<ul>Convert images to grayscale. Useful for e-Paper screens, reducing file size by another 10% to 20%. Provides no benefit to comics which only have a few coloured pages (manga).</ul>

**--color**
<ul>Don't automatically convert images to grayscale when using <b>--profile</b>.</ul>

# Other

### Performance

**--processes** *1 - 32*  
default: Core count - 1 (close to 100% utilization)  
<ul>Max number of processes to spawn. This will only improve performance if your CPU has cores to spare (it's not magic!).</ul>

<ul><b>Warning:</b> May choke lower end systems, set this to 2 or 4 if you're experiencing high memory usage.</ul>

**--sequential**  
<ul>Disable multiprocessing altogether. Use this only if you're still experiencing memory issues, or for debugging.</ul>

### Diagnostic info

**--verbose**  **-v**  
<ul>More progress messages. Can be repeated (-vv) for debug output.</ul>

**--silent**  **-s**  
<ul>Disable progress messages.</ul>

**--config**  
<ul>Print current settings and path to configuration file and exit.</ul>

**--version**  
<ul>Print current version and exit.</ul>