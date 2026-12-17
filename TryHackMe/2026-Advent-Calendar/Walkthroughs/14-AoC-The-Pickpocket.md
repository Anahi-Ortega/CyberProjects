# The Pickpocket
## Brief
You'll now run a safe stand-in for the Bandits' info stealer inside a locked-down practice machine, so you can see with your own eyes exactly what it took from Wareville, and then see the defense that stopped it.

Nothing here touches a real browser or a real account. The machine is pre-loaded with made-up logins belonging to fictional Wareville residents, and the tool only reads that practice data. It's a museum exhibit behind glass, not a loaded weapon.

### Goals
- Run a stand-in info stealer against a browser's saved logins and observe what it exposes.
- Run the same tool against a password manager vault and compare the result.

### Clues Provided
The recovered tool sits in `~/recovered-tool`.

## Walkthrough
### Step 1: Navigate to the recovered tool
```bash
cd ~/recovered-tool
ls
```

Two files are present: `peek-passwords.sh` and `peek-passwords.py`.

### Step 2: Run the stand-in info stealer against the browser store
```bash
./peek-passwords.sh
```

![Running peek-passwords.sh](../images/AoC-14/sh-run.png)

The script dumps every saved login from the browser's password store in plaintext, usernames and passwords included, along with the flag hidden among them.

### Step 3: Run the same tool against the password manager vault
```bash
./peek-passwords.sh --target vault
```

![Running peek-passwords against the vault](../images/AoC-14/sh-vault-run.png)

Pointed at the vault, the tool reports the vault is locked and comes away with nothing.

## Lessons Learned
1. **The sneakiest malware is the kind you never notice.** This tool ran silently and produced no visible symptoms, which is exactly how a real info stealer behaves.
2. **Browser-saved passwords are only as safe as the machine they're on.** The decryption key lives on the same device as the encrypted passwords, so any process running as you can fetch that key the same way the browser does.
3. **A password manager vault resists this exact attack.** The vault stays locked behind a master password that isn't stored on the machine, so the same tool that dumped the browser's passwords in plaintext retrieved nothing from the vault.
4. **One habit alone isn't enough.** A password manager, MFA, and careful downloading each close a different gap; combined, they're what kept some Wareville residents safe when others weren't.