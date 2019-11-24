### 00-custom_options.conf
   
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
               
               
### 10-sources.conf

>\## Listener configuration                          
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
>
>source s_syslog {
>  internal();
>};
>
>source s_sys {
>  system();
>  \# udp(ip(0.0.0.0) port(514));
>};
>                        
>destination d_cons { file("/dev/console"); };                        
>destination d_mesg { file("/var/log/messages"); };                        
>destination d_auth { file("/var/log/secure"); };                        
>destination d_mail { file("/var/log/maillog" flush_lines(10)); };                        
>destination d_spol { file("/var/log/spooler"); };                        
>destination d_boot { file("/var/log/boot.log"); };                        
>destination d_cron { file("/var/log/cron"); };                        
>destination d_kern { file("/var/log/kern"); };                        
>destination d_mlal { usertty("*"); };                        
>                        
>filter f_kernel     { facility(kern); };                        
>filter f_default    { level(info..emerg) and                        
>                        not (facility(mail)                        
>                        or facility(authpriv)                         
>                        or facility(cron)); };                        
>filter f_auth       { facility(authpriv); };                        
>filter f_mail       { facility(mail); };                        
>filter f_emergency  { level(emerg); };                        
>filter f_news       { facility(uucp) or                        
>                        (facility(news)                         
>                        and level(crit..emerg)); };                        
>filter f_boot   { facility(local7); };                        
>filter f_cron   { facility(cron); };                        
>                        
>\#log { source(s_sys); filter(f_kernel); destination(d_cons); };                        
>log { source(s_sys); filter(f_kernel); destination(d_kern); };                        
>log { source(s_sys); filter(f_default); destination(d_mesg); };                        
>log { source(s_sys); filter(f_auth); destination(d_auth); };                        
>log { source(s_sys); filter(f_mail); destination(d_mail); };                        
>log { source(s_sys); filter(f_emergency); destination(d_mlal); };                        
>log { source(s_sys); filter(f_news); destination(d_spol); };                        
>log { source(s_sys); filter(f_boot); destination(d_boot); };                        
>log { source(s_sys); filter(f_cron); destination(d_cron); };                        
>                        

### 30-destinations.conf

>destination d_default {                 
>  file("/appli/syslog/syslog-ng/default/${HOST}/syslog.log" template("$MSGHDR$MSG\n"));               
>};            


### 40-auditd.conf

>filter f_auditd {              
>  program('audispd')         
>};            
>      
>destination d_auditd {        
>  file("/appli/syslog/syslog-ng/filtered/unix/${HOST}/auditd/syslog.log" template("$MSG\n"));          
>};           
>          
>log {        
>  source(s_514_listen);          
>  filter(f_auditd);            
>  destination(d_auditd);            
>  flags(final);           
>};           

### 40-filebeat.conf
>           
>filter f_filebeat {program('filebeat');};          
>destination d_filebeat { file("/appli/syslog/syslog-ng/filtered/unix/${HOST}/filebeat/syslog.log" );};          
>log { source(s_514_listen); filter(f_filebeat); destination(d_filebeat); flags(final); };            

### 40-unix.conf

>filter f_unix {program('sshd') or program('sudo') or program('su');};                 
>destination d_unix { file("/appli/syslog/syslog-ng/filtered/unix/${HOST}/${PROGRAM:-unknown}/syslog.log" );};                 
>log { source(s_514_listen); filter(f_unix); destination(d_unix); flags(final); };                 
>                 
>filter f_ntpd {program('ntpd');};                 
>destination d_ntpd { file("/appli/syslog/syslog-ng/filtered/unix/${HOST}/ntpd/syslog.log" );};                 
>log { source(s_514_listen); filter(f_ntpd); destination(d_ntpd); flags(final); };                 
>                 
>filter f_unix_pam {match("^unix_pam" template("${MESSAGE}"));};                 
>destination d_unix_pam { file("/appli/syslog/syslog-ng/filtered/unix/${HOST}/pam/syslog.log" );};                 
>log { source(s_514_listen); filter(f_unix_pam); destination(d_unix_pam); flags(final); };                 
>                 
>filter f_oOoO { match("oOoO" value("MESSAGE")) };                 
>destination d_unix_oOoO { file("/appli/syslog/syslog-ng/filtered/unix/${HOST}/oOoO/syslog.log" );};                 
>log { source(s_514_listen); filter(f_oOoO); destination(d_unix_oOoO); flags(final); };                 


### 40-gtx.conf 

>filter f_gtx1 { host("docker01"); };            
>filter f_gtx2 { match("gtx"); };           
>filter f_gtx3 { not match("cron"); };               
>filter f_gtx4 { host("docker02"); };            
>             
>destination d_gtx_prd {               
>  file("/appli/syslog/syslog-ng/filtered/gtx-prd/${HOST}/syslog.log" template("$MSG\n"));           
>};          
>         
>destination d_gtx_ev {            
>  file("/appli/syslog/syslog-ng/filtered/gtx-ev/${HOST}/syslog.log" template("$MSG\n"));            
>};         
>            
>log {           
>  source(s_514_listen); filter(f_gtx1); filter(f_gtx2); filter(f_gtx3);          
>  destination(d_gtx_prd);            
>  flags(final);            
>};             
>             
>log {           
>  source(s_514_listen); filter(f_gtx4); filter(f_gtx2); filter(f_gtx3);           
>  destination(d_gtx_ev);           
>  flags(final);            
>};               

### 49-logs.conf

>log {                
>  source(s_514_listen);                 
>  destination(d_default);                
>};                

