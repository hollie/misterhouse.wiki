### INI PARAMETERS
Example
```
voice_text = MS        # Default Voice synthesis engine
voice_cmd =   MSV4   # Voice recognition
voice_names = female=>VW Kate,  male=>VW Paul,  male1=>Microsoft Mike, male2=>Microsoft Sam,
                Mary=>Microsoft Mary,  Mike=>Microsoft Mike, Sam=>Microsoft Sam, Kate=>VW Kate, Paul=>VW Paul

pronouncable_list_file=d:/mh_local/data/pronouncable_words.list
voice_cmd_prefix=

speak_apps_default =   email => voice=male rooms=all,
                      deep_thought => voice=next,
                      tagline => voice=next,
                      chatbot => voice=male,
                      top10 => voice=male,
                      timer => voice=male rooms=all,
                      tv => voice=male rooms=all,
                      phone => voice=Paul rooms=all_and_out mode=unmuted,
                      notice => rooms=all,
                      goofy => rooms=all,
                      admin => voice=male,
                      router => voice=male,
                      usgs => voice=Paul rooms=all,
                      security => voice=Kate rooms=all mode=unmuted,
                      outside => voice=Kate rooms=all,
                      weather => voice=Paul rooms=all,
            default => voice=Paul rooms=all
```