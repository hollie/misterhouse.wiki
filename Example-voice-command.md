## How to create a voice command
```perl
# this only needs to be done during initialisation so wrap it in noloop
# noloop=start
$v_pool_control        = new Voice_Cmd('{set, } pool control [on,off]');
# noloop=stop
```
## Running a voice command from user code;

```
run_voice_cmd("pool control on");
```

Thanks to Dustin Robinson to provide this sample code via the mailing list.