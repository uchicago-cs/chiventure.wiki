As Lua isn't installed on CSIL machines, linking Lua library is different from linking other libraries that Chiventure has such as Criterion, LibYAML,.. that are in the system directory.
Right now, a workaround is to point CMake to Lua files that are stored in your home directory on CSIL machine.
Step 1: Download Lua on your home directory in CSIL machine by typing in the following shell command:
    > curl -R -O http://www.lua.org/ftp/lua-5.3.3.tar.gz  
    > tar zxf lua-5.3.3.tar.gz  
    > cd lua-5.3.3  
    > make linux test (replace linux with macosx if you're on MacOS)  
More instructions on downloading Lua can be found here:
https://www.oreilly.com/library/view/creating-solid-apis/9781491986301/ch01.html

Step 2: In the chiventure directory on your CSIL machine, to build, run:
    > mkdir build  
    > cd build  
    > cmake -DLUA_INCLUDE_DIR=/home/tammytran/cs220/LUA_DIR/src/ - DLUA_LIBRARY=/home/tammytran/cs220/LUA_DIR/src/liblua.a ..  
Here, /home/tammytran/cs220/LUA_DIR/ depends on your own lua directory location on the CSIL machine.   
After this, type  
    > cmake ..  
    > make  
and you're done!