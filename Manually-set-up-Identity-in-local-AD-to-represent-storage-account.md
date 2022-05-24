# It is always recommended to use script to generate the computer account in local AD to represent your storage account
https://docs.azure.cn/en-us/storage/files/storage-files-identity-ad-ds-enable#option-two-manually-perform-the-enablement-actions

If your environment cannot support to use this option, please follow these steps to create new computer account instead.
1. Create a computer account in AD.

![image](https://user-images.githubusercontent.com/61815812/169957645-46b10abc-bf1b-4f94-99e1-d53fc9cfa4c8.png)

![image](https://user-images.githubusercontent.com/61815812/169957677-0e3be0f4-9b04-4d87-af94-fb3086944d02.png)

2.add SPN

![image](https://user-images.githubusercontent.com/61815812/169957748-43b3ce9b-1756-477d-a197-e0e2e5f6cabd.png)

3. add kerberos password

![image](https://user-images.githubusercontent.com/61815812/169957862-43028bca-ec15-4377-9050-5f910fcde58b.png)

add key:
Set-ADAccountPassword -Identity <domain-object-identity> -Reset -NewPassword $NewPassword
