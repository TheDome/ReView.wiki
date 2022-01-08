The ReMarkable has a feature called ScreenShare. This feature is aimed to be used in this application. 

# Protocol

## Discovery

The new Remarkable ScreenShare v2 does not utilize websockets anymore. Instead it is directly bound to your active network. 
Initially, the remarkable sends an UDP message containing: 
```
0000   00 00 01 7e 3a 1e 2c 55 00 00 00 20 52 89 14 65   ...~:.,U... R..e
0010   05 3b c1 f2 e6 80 a4 c4 f3 2b e8 82 7c 26 30 0e   .;.......+..|&0.
0020   5a d6 15 e2 2f df d4 da e6 0f 8e 0c 00 0a 00 00   Z.../...........
0030   70 17 0c                                          p..
```

as data. This message is repeated until an application accepts the request. 

