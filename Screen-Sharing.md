# Screen Sharing

    # TODO: document (2014-03-10)

    SOUT="#transcode{vcodec=theo,vb=800,scale=1,acodec=vorb,ab=128,channels=2, \
        samplerate=44100}:http{dst=:8060/screen.ogg}"
    cvlc screen:// --screen-fps=12 --screen-width=1920 --live-caching=100 \
        --sout-mux-caching=0 --sout="$SOUT"

    #https://wiki.videolan.org/Documentation:Streaming_HowTo/Advanced_Streaming_Using_the_Command_Line/