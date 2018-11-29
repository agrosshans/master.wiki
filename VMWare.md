# VMWare ESXi 6.7

### migrate VM from VirtualBox to ESXi 6.7

>VBoxManage export dogtab.lanathome.com -o /Users/grosshaa/VirtualBox\ VMs/dogtab.lanathome.com/dogtab.lanathome.com.ova              

>/Applications/VMware\ OVF\ Tool/ovftool --lax /Users/grosshaa/VirtualBox\ VMs/dogtab.lanathome.com/dogtab.lanathome.com.ova /Users/grosshaa/VirtualBox\ VMs/dogtab.lanathome.com/dogtab.lanathome.com.ovf                

>modify dogtab.lanathome.com.ovf                 


with:

>
  from:
    <vssd:VirtualSystemType>virtualbox-2.2</vssd:VirtualSystemType>

>

  to:

>
    <vssd:VirtualSystemType>vmx-14</vssd:VirtualSystemType>
>
  from:

>
      <Item>
        <rasd:AutomaticAllocation>true</rasd:AutomaticAllocation>
        <rasd:Caption>Ethernet adapter on &apos;Bridged&apos;</rasd:Caption>
        <rasd:Connection>Bridged</rasd:Connection>
        <rasd:ElementName>Ethernet adapter on &apos;Bridged&apos;</rasd:ElementName>
        <rasd:InstanceID>8</rasd:InstanceID>
        <rasd:ResourceSubType>**E1000**</rasd:ResourceSubType>
        <rasd:ResourceType>10</rasd:ResourceType>
      </Item>
>

  to:

> 
      <Item>
        <rasd:AutomaticAllocation>true</rasd:AutomaticAllocation>
        <rasd:Caption>Ethernet adapter on &apos;Bridged&apos;</rasd:Caption>
        <rasd:Connection>Bridged</rasd:Connection>
        <rasd:ElementName>Ethernet adapter on &apos;Bridged&apos;</rasd:ElementName>
        <rasd:InstanceID>8</rasd:InstanceID>
        <rasd:ResourceSubType>**VmxNet3**</rasd:ResourceSubType>
        <rasd:ResourceType>10</rasd:ResourceType>
      </Item>
> 

>/Applications/VMware\ OVF\ Tool/ovftool --net:"Bridged=VM Network" -ds="Local ATA Disk 1T" spacewalk.lanathome.com.ovf vi://root@server01.lanathome.com                                          


at this stage the VM should be available in ESXi                                 