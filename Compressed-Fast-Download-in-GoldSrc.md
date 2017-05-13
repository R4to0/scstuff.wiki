# Disclaimer
I am not responsible for any damages that may occur while attempting to follow the suggestions made in this tutorial. USE IT AT YOUR OWN RISK!

# Introduction
Setting up a _fastdl_ for custom content in GoldSrc Engine or Source Engine servers is common these days, uploading files to a webhost and setting url path in server.cfg _sv_downloadurl_ makes players download files faster than fetching from gameserver itself!

For Source Engine based servers, we have bzip2 compression support which decrease up to 50% the size of a file and speed up even more the download process! For GoldSrc, being a 1998 game engine, unfortunately don't have such feature, but there is a way to do it!

In 2013, Valve has started to port GoldSrc Engine to Linux, updating various elements including the http engine used by GoldSrc and they were accepting feature requests as well.

I have opened a feature request (https://github.com/ValveSoftware/halflife/issues/922) requesting bzip2 support, but instead, Alfred replied:

    The download client supports gzip content type, so just setup your download host to gzip files in your served folder.

With further researching, I found that GoldSrc is using Steam process to download files from _fastdl_ enabled servers, and Steam uses Chromium Embedded Framework, the same web engine used by Google Chrome browser, supporting almost every browser features, including gzip content encoding as well.


# How it Works
We are going to use the [same technique used to compress website pages](https://betterexplained.com/articles/how-to-optimize-your-site-with-gzip-compression/), since CEF supports it and everything is being transparent to the final user. If you want to know how this works, [Google is your friend](http://lmgtfy.com/?q=HTTP+Compression).

This flowchart explains how GoldSrc download system currently works:

![GoldSrc Download System flow chart](https://puu.sh/sDwhf/2e9542972e.png)


# Requirements
This setup is different for each webserver software, so we will focus on three [major web servers](https://w3techs.com/technologies/overview/web_server/all) for now: 

Apache Web Server:
* Custom config support via .htaccess or direct editing webserver config files
* Rewrite module support ([mod_rewrite](http://httpd.apache.org/docs/current/mod/mod_rewrite.html))
* GZIP module support ([mod_deflate](http://httpd.apache.org/docs/current/mod/mod_deflate.html))
* Headers module support ([mod_headers](http://httpd.apache.org/docs/current/mod/mod_headers.html))

NGINX (non reverse proxy mode):
* Direct editing webserver config files
* GZIP static module support ([ngx_http_gzip_static_module](http://nginx.org/en/docs/http/ngx_http_gzip_static_module.html))
* Gunzip module support ([ngx_http_gunzip_module](http://nginx.org/en/docs/http/ngx_http_gunzip_module.html))
* GZIP dynamic module support ([ngx_http_gzip_module](http://nginx.org/en/docs/http/ngx_http_gzip_module.html))

Microsoft IIS (Windows Server and/or Azure Web Services):
* Dynamic and/or Static compression features ([httpCompression](https://www.iis.net/configreference/system.webserver/httpcompression))
* URL Rewrite extension ([URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite))

General:
* 7-zip or any file compressor (for pre-compressing files with gzip if you don't want to use on the fly compression)

# Pre-compressing files to save CPU and disk space
It's highly recommended to compress all the files in your fastdl. For this I made a tiny drag 'n drop batch file. Save this content as **compress.bat** with notepad or similar text editor.

    @echo off
    setlocal disabledelayedexpansion
    rem R4to0's drag and drop compression script v2.1
    rem Drag n drop your folders and files over this script
    rem Requires 7-zip installed
    
    rem If you want to use custom extensions, change this
    set extension=gz
    
    rem Make sure this is pointed to a 7zip binary
    set compressor="C:\Program Files\7-Zip\7z.exe"
    
    rem WARNING WARNING WARNING: THIS WILL DELETE UNCOMPRESSED FILES AFTER COMPRESSION.
    rem "true" to delete, "false" to keep
    set deleteorigin=false
    
    rem Check if 7zip binary exists
    if not exist %compressor% (
    	echo Error: compressor not found. Open this script with notepad and set 7zip path.
    	pause
    	exit
    )
    :start
    
    rem Use single input dir/file at time
    pushd %~pd1
    
    rem If input is empty, go to end of file (ends script)
    if [%1==[ goto :EOF
    
    rem If input is a directory
    if exist %1\* (
    	rem Enumerate files in every folder and compress
    	for /r %1 %%g in (*.*) do (
    		set file="%%g"
    		call :compression
    	)
    ) else (
    rem if input is a file
    set file=%1
    call :compression
    )
    
    rem Compression process
    :compression
    if exist %file% (
    	%compressor% u -tgzip -mx=9 %file%.%extension% %file% -x!*%extension%
    	if exist %file%.%extension% (
    		if %deleteorigin% == true (
    			echo WARNING! DELETING ORIGIN FILE %file%
    			rem remove read only flag
    			attrib -R %file%
    			rem Delete file!!!
    			del %file%
    		)
    	) else ( 
    		echo Compression failed! File %file% 
    	)
    )
    shift
    popd
    goto start


Select your files and drag them over your **compress.bat** file.

![GoldSrc Download System flow chart](http://puu.sh/vzCvY/782b8c147c.png)

For Linux users, you can use the following bash script

    TODO

# Serving pre-compressed files
If compressed files doesn't exist, the webserver will send the non-compressed file instead, unless if set it up to compress on the fly (not recommended).


## Apache
Add the following to your .htaccess or config files:

    ### START GOLDSRC COMPRESSION SETUP ###
    # Add this to your .htaccess or your .conf webserver files
    # If pre-compressed files does not exist,
    # apache will fallback to standard file extensions!
    
    <IfModule mod_rewrite.c>
    # Enable rewrite engine
    RewriteEngine on
    
    # Make sure the browser supports gzip encoding before we send it
    # without it, Content-Type will be "application/x-gzip"
    # We use original gz extension, feel free to change if you want
    # just don't forger to change in FilesMatch and ForceType directives
	# as well renaming all files.
    RewriteCond %{HTTP:Accept-Encoding} \b(x-)?gzip\b
    RewriteCond %{REQUEST_FILENAME}.gz -s
    RewriteRule ^(.+) $1.gz [L]
    </IfModule>
    
    # Do stuff if requested file extension is .gz
    # Change it if you modified in RewriteCond
    <FilesMatch .gz$>
    	# Set gz mimetype. This is needed to avoid problems
		# with certain files such as txt files
    	ForceType application/octet-stream
    
    	<IfModule mod_headers.c>
    	# REQUIRED! Send gzip response.
    	# In other words: tell to the client that file is gzipped
    	Header set Content-Encoding gzip
    	</IfModule>
    </FilesMatch>
    ### END GOLDSRC COMPRESSION SETUP ###

## NGINX
If you use NGINX as your webserver software add the following to your server {} block:

    location /path/to/your/svencoop/ {
    	gzip_static on; # Enable static GZIP support
    }

## IIS (Experimental config)
If you use Microsoft's Internet Information Services Webserver, add the following to your web.config

    <?xml version="1.0" encoding="UTF-8"?>
    <configuration>
    	<system.webServer>
    		<rewrite>
    			<rules>
    				<!-- Main rule to 'redirect' ALL requests to gzip version -->
    				<rule name="Set GZIP rule" enabled="true" stopProcessing="true">
    					<match url="\.*" ignoreCase="true" />
    					<conditions logicalGrouping="MatchAll">
    						<add input="{HTTP_ACCEPT_ENCODING}" pattern="gzip" ignoreCase="true" /> <!-- If client accepts gzip encoding -->
    						<add input="{REQUEST_FILENAME}.gz" matchType="IsFile" negate="false"/> <!-- If .gz file exists -->
    					</conditions>
    					<action type="Rewrite" url="{URL}.gz" /> <!-- Redirect to .gz file -->
    				</rule>
    			</rules>
    			<outboundRules>
    			<!-- IMPORTANT! Set the switches for the response encoding -->
    				<rule name="Rewrite GZIP header" preCondition="IsGZ" stopProcessing="false">
    					<match serverVariable="RESPONSE_Content_Encoding" pattern=".*" />
    					<action type="Rewrite" value="gzip" />
    				</rule>
    				<!-- Set the matches for the response encoding switches -->
    				<preConditions>
    					<preCondition name="IsGZ">
    						<add input="{PATH_INFO}" pattern="\.gz$" /> <!-- If request match a .gz file, send gzip response header -->
    					</preCondition>
    				</preConditions>
    			</outboundRules>
    		</rewrite>
    		<staticContent>
    			<!-- Set .gz mime type -->
    			<remove fileExtension=".gz" />
    			<mimeMap fileExtension=".gz" mimeType="application/octet-stream" />
    		</staticContent>
    		<!-- Enable static compression, disable dynamic compressison //-->
    		<urlCompression doStaticCompression="true" doDynamicCompression="false" />
    	</system.webServer>
    </configuration>

# Serving files with on-the-fly compression

# Conclusion

_- Work in Progress_