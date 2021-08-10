### What exactly is HomeNet then?
HomeNet is the server part of the system. It is designed to run on a machine the whole day. CMake and QT for networking was chosen to make porting and cross compiling of this software as easy as it can be.\
Additional to this, the whole project was written in standard C++ 17 without ANY UNIX calls or similar things. Anything platform-specific (Networking) is managed through QT, what makes development easier, and porting too. 
### How?
HomeNet uses a very simple system for drivers: Python. \
It is possible to run Python functions from C/C++, this makes this project fairly easy to develop drivers for. HomeNet just calls a couple of functions and the rest is up to the driver to get the data in somehow.
### What data?
Any! \
HomeNet is just a "framework" to take the boring and annoying task of storing and managing your data from you. It creates history files for you and in the near future even the UI isn't something you have to mess with, not even data transmission over networks! All of this is so you can build your data logging in minutes instead of days or months, all the long, stupid and boring stuff is already done for you!