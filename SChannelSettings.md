# SChannelSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IsSingleInstance** | Key | String | Specifies the resource is a single instance, the value must be 'Yes' |Yes|
| **TLS12State** | Write | String | Specifies the state of TLS 1.2 for the .Net Framework 3.5 and 4.0 (not required for v4.6 and above) |Enabled, Disabled, Default|
| **DiffieHellmanMinClientKeySize** | Write | UInt32 | Minimum client key size for the Diffie-Hellman key exchange algorithm |1024, 2048, 3072, 4096|
| **DiffieHellmanMinServerKeySize** | Write | UInt32 | Minimum server key size for the Diffie-Hellman key exchange algorithm |1024, 2048, 3072, 4096|
| **KerberosSupportedEncryptionType** | Write | StringArray[] | Supported Kerberos Encryption Types |DES-CBC-CRC, DES-CBC-MD5, RC4-HMAC-MD5, AES128-HMAC-SHA1, AES256-HMAC-SHA1|
| **EnableFIPSAlgorithmPolicy** | Write | Boolean | Specifies if the FIPS Algorithm Policy is enabled ||

## Description

This resource is responsible for configuring various Secure Channel settings.

## Examples

### Example 1


This example shows how to configure SChannel.


```powershell
    Configuration Example
    {
        param ()

        Import-DscResource -ModuleName SChannelDsc

        node localhost
        {
            SChannelSettings 'ConfigureSChannel'
            {
                IsSingleInstance                = 'Yes'
                TLS12State                      = 'Enabled'
                DiffieHellmanMinClientKeySize   = 4096
                DiffieHellmanMinServerKeySize   = 4096
                KerberosSupportedEncryptionType = @("RC4-HMAC-MD5","AES128-HMAC-SHA1","AES256-HMAC-SHA1")
                EnableFIPSAlgorithmPolicy       = $false
            }
        }
    }
```

