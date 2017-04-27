... yes, you read it right!


# Introduction
A few of server ops don't know, but you can set up something like bzip2 does in Source games for a fast download url. Thanks to the 2013 engine update and Steam moving it's web engine to Chromium Embedded Framework this becomes possible!

And the final result is: Faster downloads and less bandwidth usage!


# How works
In Source games (such as TF2 and CSS), a request is made from game to the webserver while acquiring custom files from server, for every single file. First, the game tries to get a file in bz2 format (eg.: maps/vsh_something.bsp.bz2) and if fails, fallback to standard format (eg.: maps/vsh_something.bsp), and if fail again the game ignores file.

In GoldSrc it's a little different because we will use CEF web engine for this task. [We are going to use a feature that browsers already does when a user visit a site](https://en.wikipedia.org/wiki/HTTP_compression) since CEF is a client browser engine. In any trouble, [Google is your friend](http://lmgtfy.com/?q=HTTP+Compression).

I made a flowchart to show how GoldSrc download system works:

![GoldSrc Download System flow chart](https://puu.sh/sDwhf/2e9542972e.png)
<p align="center">(This flow chart is old and are going to be replaced later)</p>


# Requirements

Apache Web Server:
* Custom config support, either via .htaccess or direct editing webserver config files
* Rewrite module support (mod_rewrite)
* GZIP module support (mod_deflate)
* Headers module support (mod_headers)

NGINX (non reverse proxy mode):
_TODO_

General:
* 7-zip or any file compressor (for pre-compressing files with gzip if you don't want to use on the fly compression)

# Pre-compressing files to save CPU and disk space
It's highly recommended to compress all the files in your fastdl. For this I made a tiny drag 'n drop batch file. Just save this content as **svenzip.bat** with notepad or similar, then drag files over your .bat file.

    @Echo Off
    :Start
    If [%1==[ Goto :EOF
    PushD %~pd1
    "C:\Program Files\7-Zip\7z.exe" u -tgzip -mx=9 "%~nx1".svenzip %1
    rem WARNING: THIS WILL DELETE UNCOMPRESSED FILES AFTER COMPRESSION.
    rem If you don't want this, change 'del %1' to 'rem del %1'
    if exist "%~nx1".svenzip (
        del "%1"
    ) else (
        echo "Compression failed! File %1"
    )
    Shift
    PopD
    Goto Start

For Linux users, you can use the following bash script

    TODO

# Serving pre-compressed files
You have to compress all files previously. If compressed files does not exists, the webserver will send non-compressed files, unless if set it up to compress on the fly (not recommended).
Add this to your .htaccess or Apache config files:

    ### START GOLDSRC COMPRESSION SETUP ###
    # Add this to your .htaccess or your .conf webserver files
    # If pre-compressed files does not exist,
    # apache will fallback to standard file extensions!
    
    <IfModule mod_rewrite.c>
    # Enable rewrite engine
    RewriteEngine on
    
    # Make sure the browser supports gzip encoding before we send it
    # without it, Content-Type will be "application/x-gzip"
    # We use svenzip to avoid conflict with other formats, feel free to change if you want
    # just don't forger to change in FilesMatch and ForceType directives as well.
    RewriteCond %{HTTP:Accept-Encoding} \b(x-)?gzip\b
    RewriteCond %{REQUEST_FILENAME}.svenzip -s
    RewriteRule ^(.+) $1.svenzip [L]
    </IfModule>
    
    # Do stuff if requested file extension is .svenzip
    # Change it if you modified in RewriteCond
    <FilesMatch .svenzip$>
    	# Set svenzip mimetype.
    	ForceType application/octet-stream
    
    	<IfModule mod_headers.c>
    	# REQUIRED! Send gzip response.
    	# In other words: tell to the client that file is gzipped
    	Header set Content-Encoding gzip
    	</IfModule>
    </FilesMatch>
    ### END GOLDSRC COMPRESSION SETUP ###

# Conclusion

_- Work in Progress_