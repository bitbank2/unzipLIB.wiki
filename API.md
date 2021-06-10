## Public API
The UNZIP class exposes a few simple methods detailed below. The more challenging part of using it is when you're using a new type of media/file and need to write your own callback functions. Those are documented below the API section.<br>

This is the entire class definition<br>

```C
class UNZIP {
  public:
    int openZIP(uint8_t *pData, int iDataSize);
    int openZIP(char *szFilename, ZIP_OPEN_CALLBACK *pfnOpen, ZIP_CLOSE_CALLBACK *pfnClose, ZIP_READ_CALLBACK *pfnRead, ZIP_SEEK_CALLBACK *pfnSeek);
    int closeZIP();
    int openCurrentFile();
    int closeCurrentFile();
    int readCurrentFile(uint8_t *buffer, int iLength);
    int getCurrentFilePos();
    int gotoFirstFile();
    int gotoNextFile();
    int locateFile(const char *szFilename);
    int getFileInfo(unz_file_info *pFileInfo, char *szFileName, int iFilenameBufferSize, void *extraField, int iExtraFieldBufferSize, char *szComment, int iCommentBufferSize); // get info about the current file
    int getLastError();
    int getGlobalComment(char *destBuffer, int iBufferSize);

  private:
    ZIPFILE _zip;
};
```

The class is basically a C++ wrapper of C code which does all of the actual work. The ZIPFILE structure is kept private, but is passed as a pointer to the 'worker' functions. This makes it easy to lift out the C code if you want to use it in a pure C project. Here are details of each method:<br>
<br>
**int openZIP(uint8_t *pData, int iDataSize)**<br>
There are two versions of the open method - one for ZIP files in memory (RAM & FLASH) and another for ZIPs coming from a file or other media. All return 0 (UNZ_OK) for success, non-0 for failure (see error codes). The success or failure depends not just on the file successfully opening, but also on the ZIP file header being parsed.<br>
<br>
**int closeZIP()**<br>
You can call this any time to close the file handle associated with your ZIP file. For ZIP files coming from memory, this has no effect.<br>
<br>
**int openCurrentFile()**<br>
This library is based on the minizip/unzip open source code within zlib. The files within the ZIP archive are navigated with other methods and then the current file must be explicitly opened to read from it. This needs to be called before reading from the current file<br>
<br>
**int readCurrentFile(uint8_t *buffer, int iLength)**<br>
Reads any number of bytes from the currently opened file. It returns the number of bytes read or 0 for end of file. A negative value is an error code. It will return UNZ_PARAMERROR if you try to read before calling openCurrentFile().<br>
<br>
**int getCurrentFilePos()**<br>
Returns the read position of the currently open file. There is no seeking within compressed files.<br>
<br>
**int gotoFirstFile()**<br>
Resets the current file to be the first in the ZIP archive.<br>
<br>
**int gotoNextFile()**<br>
Steps to the next file in the ZIP archive. This can be used to list all files in the archive if you don't have a specific name to match.<br>
<br>
**int locateFile(const char *szFilename)**<br>
Searches the archive for a file which matches the given name. Returns UNZ_OK if found and that file becomes the current file.<br>
<br>
**int getFileInfo(unz_file_info *pFileInfo, char *szFileName, int iFilenameBufferSize, void *extraField, int iExtraFieldBufferSize, char *szComment, int iCommentBufferSize)**<br>
Returns info about the name and size of the current file.<br>
<br>
**int getLastError()**<br>
Returns the last error. UNZ_OK is the value for successful operations.<br>
<br>
**int getGlobalComment(char *destBuffer, int iBufferSize)**<br>
Returns the ZIP archive global comment (if any). It returns the number of bytes copied or an error code.<br>
<br>

## The Callback Functions
There are 4 callback functions defined by unzipLIB. If you're reading a ZIP archive from memory then you don't need to provide any callback functions.<br>
<br>
The 4 callback functions need to be implemented if you're working with files or other media types. They implement the standard functions of open, close, read, and seek:<br>

```C
typedef void * (ZIP_OPEN_CALLBACK)(char *szFilename, int32_t *pFileSize);
typedef void (ZIP_CLOSE_CALLBACK)(void *pHandle);
typedef int32_t (ZIP_READ_CALLBACK)(PNGFILE *pFile, uint8_t *pBuf, int32_t iLen);
typedef int32_t (ZIP_SEEK_CALLBACK)(PNGFILE *pFile, int32_t iPosition, int iType);
```

The challenge with the file system callbacks is that file access on Arduino is usually not associated with a simple file handle, but with a C++ class. In order to manage this in a generic way that will work for all possible systems, the UNZIP class holds onto a `void *` pointer which you would like use to hold a class pointer. Let's look at the ZIP_CLOSE_CALLBACK function I wrote for the Arduino SD library to understand how this is done:<br>

```C
void ZIPCloseFile(void *p)
{
  ZIPFILE *pzf = (ZIPFILE *)p;
  File *f = static_cast<File *>(pzf->pHandle);
  if (f != NULL)
    f->close();
}
```

The trick to making it all work is just to use `static_cast` to convert the `void *` into whatever class you need to access files.<br>
<br>
See the sdcard example sketche for how to implement the other callback functions.<br>



