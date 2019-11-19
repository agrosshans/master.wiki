>00-custom_options.conf               
>options {               
>    flush_lines (0);               
>    time_reopen (10);               
>    chain_hostnames (off);               
>    use_dns (no);               
>    dns-cache(no);               
>    use_fqdn (no);               
>    create_dirs (yes);               
>    keep_hostname (yes);               
>    log-msg-size (65536);               
>    time-reopen (15);               
>};               
               
               
>10-sources.conf               
>## Listener configuration               
>               
>source s_514_listen {               
>  network (               
>    transport("udp")               
>    port(514)               
>  );               
>  network (               
>    transport("tcp")               
>    port(514)               
>    max-connections(50000)               
>  );               
>};               

