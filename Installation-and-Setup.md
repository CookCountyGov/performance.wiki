# Installation and Setup

## New to Ruby and Jekyll? Here is one way to set it up on Windows:
1. Download Ruby Installer (use version 2.4.3-1 or the latest version recommended under "WHICH VERSION TO DOWNLOAD?") from https://rubyinstaller.org/downloads/ 
2. Run setup  
3. Run ridk install if it asks. Use all default options. This will install a series of things and may take a while. 
4. To update Ruby in the future you must download and re-run the ruby installer. For minor version updates (ex 2.4.3 to 2.4.4) it can be reinstalled in the same directory. For larger updates (2.4 to 2.5) it must be a new directory. See https://github.com/oneclick/rubyinstaller2/wiki/FAQ#user-content-update-install for more information.  
5. After ruby is installed, close and reopen PowerShell or the command line. 
6. Type "ruby –v" and enter. This should tell you the current ruby version it is using. 
7. Install jekyll and bundler by running "gem install jekyll bundler" (https://jekyllrb.com/docs/windows/#installation-via-rubyinstaller) 
8. Check if Jekyll installed properly: jekyll –v 

## Install Git
1. If you do not have git installed, download and install Git at https://git-scm.com/download/win. You may have git installed already if you use TFS Server.