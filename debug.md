# Debug MATE

This page contains some tips to help to debug MATE issues

## mate-file-manager (caja)

See [Caja debug](./applications-caja#debug "applications:caja").

    
    
    gdb caja `pidof caja`

## mate-screensaver

    
    
    killall mate-screensaver
    mate-screensaver --debug

## mate-settings-daemon

    
    
    killall mate-settings-daemon
    mate-settings-daemon --no-daemon --debug

## mate-window-manager (marco)

    
    
    MARCO_DEBUG=1 marco --replace
