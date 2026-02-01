## SYNOPSIS
Disables specified TLS/SSL protocols by writing SCHANNEL registry values.

## SYNTAX

```
Disable-TlsProtocol [-Protocol] <SChannelSslProtocols[]> [-Client] [-SetDisabledByDefault] [-Force]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Disables SCHANNEL protocol keys under
HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols
for the server-side `Server` key by default.
Use the `-Client` switch to
operate on the `Client` key instead.
The command will create the target
key if it does not exist and set the `Enabled` DWORD to `0`.

Optionally, when `-SetDisabledByDefault` is specified the command will
also write `DisabledByDefault = 1` (opt-in only).

## EXAMPLES

### EXAMPLE 1
```
Disable-TlsProtocol -Protocol Ssl3
```

Disables SSL 3.0 for server-side connections by setting the `Enabled`
registry value to 0.

### EXAMPLE 2
```
Disable-TlsProtocol -Protocol Tls -Client
```

Disables TLS 1.0 for client-side connections.

### EXAMPLE 3
```
Disable-TlsProtocol -Protocol Ssl2, Ssl3 -SetDisabledByDefault
```

Disables SSL 2.0 and SSL 3.0 for server-side connections and also sets
the `DisabledByDefault` registry value to 1.

### EXAMPLE 4
```
Disable-TlsProtocol -Protocol Tls -Force
```

Disables TLS 1.0 for server-side connections without prompting for
confirmation.

## PARAMETERS

### -Client
When specified, operate on the protocol `Client` registry key instead of
the default `Server` key.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
Suppresses confirmation prompts.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Protocol
One or more protocol names to disable.
Accepts values from the
`[SChannelSslProtocols]` enum such as `Ssl2`,
`Ssl3`, `Tls`, `Tls11`, `Tls12`, `Tls13`, `Dtls1`, `Dtls12`.

```yaml
Type: SChannelSslProtocols[]
Parameter Sets: (All)
Aliases:
Accepted values: Ssl2, Ssl3, Tls, Tls11, Tls12, Tls13, DTls1, DTls12

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SetDisabledByDefault
When specified, also set the `DisabledByDefault` DWORD to 1.
This is an
opt-in behavior to avoid unintentionally changing additional registry
values.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None.
## OUTPUTS

### None.
## NOTES

## RELATED LINKS




