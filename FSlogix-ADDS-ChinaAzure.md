# Set up FSlogix with ADDS authentication in China Azure

Reference Doc:
https://docs.azure.cn/en-us/virtual-desktop/create-file-share#assign-users-permissions-on-the-azure-file-share
https://docs.azure.cn/en-us/storage/files/storage-files-identity-ad-ds-enable#option-one-recommended-use-azfileshybrid-powershell-module

# Steps
1.Create a Storage Account and enable ADDS authenticate in portal
![image](https://user-images.githubusercontent.com/61815812/169768188-d30b502f-4f09-45a7-afbc-ce92a24aca37.png)

2.Configure computer account in AD
* via Join-AzStorageAccount script
https://docs.azure.cn/en-us/storage/files/storage-files-identity-ad-ds-enable#run-join-azstorageaccount
* manually add computer account
pay attention on kerberos key
![image](https://user-images.githubusercontent.com/61815812/169768978-318acd0a-1ae9-42e3-a0ec-422358ed75eb.png)
![image](https://user-images.githubusercontent.com/61815812/169774156-c9fe00d5-de58-4723-9a6a-556dc9124533.png)


3.assign share level permission
You can assign them to specific Azure AD users/user groups and you can assign them to all authenticated identities as a default share level permission.
![image](https://user-images.githubusercontent.com/61815812/169769989-c70db18f-3340-4fef-933a-c743d45d1531.png)


4. Configure regedit on each session host
Computer > HKEY_LOCAL_MACHINE > SOFTWARE > FSLogix.
![image](https://user-images.githubusercontent.com/61815812/169770199-c8abc442-da99-4ab0-a44e-14cb4f0fc385.png)

5. use RDP app or web client to access avd
* cloud service AVD authentication
* RDP authentication to session host
![image](https://user-images.githubusercontent.com/61815812/169770511-aa6f0295-d519-40c6-9e7b-8d1b18e10b06.png)

# Troubleshoot
* a computer account or servicelogonaccount is a must
* use "net use" with storage account key to mount in AVD desktop
* use "net use" with domain user and password to mount in AVD desktop
* use frstray.exe to find logs
![image](https://user-images.githubusercontent.com/61815812/169774396-00865194-b071-4177-a728-bbe041b09127.png)




