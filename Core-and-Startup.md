# MisterHouse Core

Here are the basic steps of the MisterHouse program:

1) Read config files and initialise things

2) Setup the OLE Text To Speech (TTS) item or Festival socket port\
   Setup the OLE Voice Recognition item or socket to the viavoice_server on linux\
   Setup the serial items\
   Setup the tcp socket ports

3) Read and evaluate/compile the user event code into the mh_temp.user_code file:\
       Optional *.mht files are processed by mh/lib/read_table_*.pl, creating *.mhp files.\
       Objects are evaluated and created.\
       Everything else is put into a &user_loop function (at the end of mh_temp.user_code file).\

4) Loop until exit, each pass executing:\
       Set global time/date variables\
       Check for voice commands\
       Read/write socket data\
       Read/write serial data\
       Check for timers actions\
       Check for external command files\
       Evaluate the &user_loop function\
       Sleep for a while (default is 50 milliseconds), so mh does not hog the CPU.\
