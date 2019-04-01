# Introduction

In this example app we will show how to power on and off a VM as well as how to delete a vApp and a VM.

To start either git clone the project and `cd` into the `power-off-vm` example or follow the steps from the `Home` page of the Wiki and build a project from scratch and follow along from here.

# VM power operations
Powering on and off a VM is as easy as a few lines of code. 

To do this we need the VM uuid of the VM we want to power on/off. 

Since we have the name of the vApp we just created we can find the uuid of the vApp by getting all the vApps from the vDC, checking the names, and getting the uuid for our newly created vApp.

This method of finding what a vApp's uuid is based on it's name works because vApp's name are unique. You will find this out yourself if you  try to create a vApp with the same exact name as an existing one as iland's API will not allow you to. 
```
VappListResponse vapps = vdcResource.getVappsForVdc(vdcUuid);
String vappUuid = "";
for (VappResponse vapp : vapps) {
    if(vapp.getName().equals(vappName)) {
        vappUuid = vapp.getUuid();
        break;
    }
}
```
So now that we have the vApp we created we can find the uuid of it's VM.

We can do that we the following code:
```
VappResource vappResource = apiClient.getVappResource();
VmListResponse vms = vappResource.getVmsForVapp(vappUuid);
VmResponse vm = vms.getData().get(0);
```
Now that we have the `VmResponse` object of the scratch VM we just made we can now do power operations on it. 

Power operations with iland's Java SDK are as easy as this:
```
TaskResponse startVm = vmResource.powerOnVm(vm.getUuid(), false);
TaskResponse stopVm = vmResource.powerOffVm(vm.getUuid());
```
Remember to declare a `TaskResponse` when calling `powerOn` and `powerOff` so you can track when the task is synced and thus the power state of your VM. 
# Deleting VMs and vApps
Deleting a vApp or a VM is easy. All you need is the UUID of the resource you want to delete and the permissions to delete it.

Here is an example of how to delete a vApp/VM.
```
vmResource.deleteVm(vmUuid);
vappResource.deleteVapp(vappUuid);
```