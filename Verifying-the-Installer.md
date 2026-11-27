# Verifying the Installer

Releases are Authenticode-signed with a self-signed certificate (`CN=GridSim`, valid to 2029-10-05), thumbprint:

    86DD43B731D2B8A5133972F7B7C91C0FDA8EB721

In PowerShell:

    Get-AuthenticodeSignature .\ElexonConsole-0.1.0-win-x64-Setup.exe | Format-List Status, SignerCertificate

The signer thumbprint must match. Status reads `UnknownError` ("not trusted") unless you import the certificate, which you need not do. The signature proves the file is unchanged since signing; Windows SmartScreen can still warn because no public certificate authority vouches for it.
