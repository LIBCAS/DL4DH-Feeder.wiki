## User accounts

The DL4DH Feeder and Kramerius+ use a Keycloak server as an Identity provider. To access applications, you have to create a user account in the keycloak's realm and set a few roles in the realm. Currently, there are two roles:

- `user`
- `dl4dh-admin`

The first role `user` is for any unprivileged account. If the user account does not have any role, the system works with the account as an account with `user` role. The second role `dl4dh-admin` allows the user to access Kramerius+. Both roles can use basic functionality in Feeder (exports, history).

## Uživatelské účty

DL4DH Feeder a Kramerius+ používají jako poskytovatele identity server Keycloak. Pro přístup k aplikacím si musíte vytvořit uživatelský účet v realm-u a nastavit několik rolí v něm. V současné době existují dvě role:

- `user`
- `dl4dh-admin`

První role `user` je pro jakýkoli neprivilegovaný účet. Pokud uživatelský účet nemá žádnou roli, systém s účtem pracuje jako s účtem s rolí `user`. Druhá role `dl4dh-admin` umožňuje uživateli přístup ke Kramerius+. Obě role mohou využívat základní funkcionalitu Feederu (exporty, historie).