# handy_tk_utilities
See [original](http://misterhouse.sourceforge.net/lib/handy_tk_utilities.html)

## SYNOPSIS
None

## DESCRIPTION
None

## INHERITS
none

## INI PARAMETERS
None


## METHODS
| Method | Description |
|-------|-------|
| `tk_button`<br/>`tk_mbutton` |Use these functions to add a Tk button widget to the MisterHouse tk grid (tk_button) or the tk menu_bar (tk_mbutton). `&tk_button` will accept multiple variables, displaying them in a row in the grid.<br/>Usage:<br/>`&tk_mbutton('Button Name', \&subroutine);`<br/`&tk_button('Button1', \&sub1);`<br/>`&tk_button('Button1', \&sub1, 'Button2', \&sub2,'Button3', \&sub3);`<br/>Examples:<br/>`&tk_mbutton('Help', \&help);`<br/>`&tk_button('Reload(F1)', \&read_code, 'Pause (F2)', \&pause,`<br/>`             ' Exit (F3) ', \&sig_handler, 'Debug(F4)',  \&toggle_debug,`<br/>`             'Log(F5)', \&toggle_log);` |
| `tk_checkbutton` | tAdds a Tk checkbutton widget to the MisterHouse tk grid. It will accept multiple variables, displaying them in a row in the grid.<br/>Usage:<br/>`  &tk_checkbutton('text',  \&var1);``  &tk_checkbutton('test1', \&var1, 'text22', \&var22, 'text3', \&var33);`<br/>Examples:<br/>`
  &tk_checkbutton('Debug on', \$config_parms{debug});`<br/>`  &tk_checkbutton('Sleeping Parents', \$Save{sleeping_parents},`<br/>`                  'Sleeping Kids', \$Save{sleeping_kids});`|
| `tk_entry` | Use this function to allow for arbitrary data to be entered via the MisterHousetk grid.<br/>Usage:<br/>`  &tk_entry('Entry label:', $state_based_object);`<br/>`  &tk_entry('Entry label:', \$variable);`<br/>`  &tk_entry('Entry label:', \$variable, 'Entry label2:, \$variable2);`<br/>Example:<br/>`  &tk_entry('Sleep time:', \$Loop_Sleep_Time);`<br/>`  &tk_entry('Test in 1', \$Save{test_input1}, 'Test in 2', \$Save{test_input2});`<br/>Note: The `$variable` reflects the data, as it is being entered. If you want to test on the data only after the RETURN key has been hit, use `%Tk_results` array. The `$variable` is copied to `$Tk_results{'Entry label:'}` only after the RETURN key has been entered.<br/>Now you can now also use a state based object (like Generic_Item) to store/monitor/change the tk_entry text.<br/>Examples:<br/>`  &tk_entry('TV search', `$Save{tv_search});`<br/>`  if ($state = $Tk_results{'TV search'}) {`<br/>`     run qq[get_tv_info -times all -keys "$state"];`<br/>`     set_watch $f_tv_file;`<br/>`     undef $Tk_results{'TV search'};`<br/>`  }`<br/><br/>`  $mp3_search_text =  new Generic_Item;`<br/>`  $mp3_search_text -> tie_event('print_log "mp3 search text is now $state"');`<br/>`  &tk_entry('mp3 Search', $mp3_search_text);` |
| `tk_label`<br/>`tk_mlabel` | Use these functions to add a Tk label widget to the MisterHouse tk grid (`tk_label`) or the tk menu_bar (`tk_mlabel`). To avoid duplicate labels after a reload, pass a label name as a 2nd parm.<br/>Usage:<br/>`  &tk_mlabel(\$variable, $label);`<br/>Example:<br/>`  &tk_mlabel(\$Save{email_flag}, 'email flag');` |
| `tk_radiobutton` | Use this function to create radio buttons in the MisterHouse tk grid. If labels are not specified, the values are displayed.<br/>Usage:<br/>`  &tk_radiobutton('Button label:', $state_based_object, ['value1', 'value2', 'value3']);`<br/>`  &tk_radiobutton('Button label:', \$variable, ['value1', 'value2', 'value3']);`<br/>`  &tk_radiobutton('Button label:', \$variable, ['value1', 'value2', 'value3'],`<br/>`                                            ['label1', 'label2', 'label3']);`<br/>Examples:`  &tk_radiobutton('Mode',  \$Save{mode}, ['normal', 'mute', 'offline']);`<br/>`  &tk_radiobutton('Debug', \$config_parms{debug}, [1, 0], ['On', 'Off']);`<br/>`  &tk_radiobutton('Tracking', \$config_parms{tracking_speakflag}, [0,1,2,3],`<br/>                  ['None', 'GPS', 'WX', 'All']);`````` <br/>`  my $alarm_states = "Disarmed,Disarming,Arming,Armed,Violated,Exit Delay,Entry Delay";`<br/>`  my @alarm_states = split ',', $alarm_states;`<br/>`  $alarm_status    = new Generic_Item;`<br/>`  &tk_radiobutton('Security Status', $alarm_status, [@alarm_states]);`<br/><br/>`  $v_alarm_status  = new Voice_Cmd "Set the alarm to [$alarm_states]";`<br/>`  $v_alarm_status -> tie_items($alarm_status);`<br/>`  print_log "Alarm status changed to $state" if $state = state_now $alarm_status;` |

See `mh/code/examples/tk_examples.pl` for more tk_* examples.


## AUTHOR


## SEE ALSO


