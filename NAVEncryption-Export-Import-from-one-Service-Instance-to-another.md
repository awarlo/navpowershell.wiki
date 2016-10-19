Powershell for loading encryption key created in one service instance to another. For use with SQL Azure databases when running more than one service tier (i.e. one for WinAuth and one for NAVUserPassword).

    # Import NAVAdminTools first

    # Parameters
    $Encryption_Key_Password = "Alka2016!"
    $DatabaseUserName = "navtest"
    $DatabasePassword = "rougE-rT_vB2016!"

    $EncryptionKeyFilePath = "c:\cgi\sqlencryption\EncryptionKey.key" # REMEMBER FILE EXTENSION (.Key)

    $ExportFromServiceTier = "TEMP"
    $ImportToServicetier = "TEST"
    $ApplicationDatabaseServer = "alkaassql001.database.windows.net"
    $ApplicationDatabaseName = "dynamicsnav-test-sql"

    # Execution             
    $Secure_String_KeyPassword = ConvertTo-SecureString $Encryption_Key_Password -AsPlainText -Force
    $Secure_String_NAVPassword = ConvertTo-SecureString $DatabasePassword -AsPlainText -Force
    $PSApplicationDatabaseCredentials = New-Object System.Management.Automation.PSCredential ($DatabaseUserName,        $Secure_String_NAVPassword)

    Export-NAVEncryptionKey -KeyPath $EncryptionKeyFilePath -ServerInstance $ExportFromServiceTier -Force -Password    $Secure_String_KeyPassword

    Import-NAVEncryptionKey -ApplicationDatabaseName $ApplicationDatabaseName -ApplicationDatabaseServer    $ApplicationDatabaseServer -KeyPath $EncryptionKeyFilePath -Force -Password $Secure_String_KeyPassword -ServerInstance    $ImportToServicetier -ApplicationDatabaseCredentials $PSApplicationDatabaseCredentials
