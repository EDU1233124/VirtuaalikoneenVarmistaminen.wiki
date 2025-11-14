# Virtuaalikoneiden hallinta **Powershell**-skriptien avulla
VMware-pohjaisten virtuaalikoneiden hallintaan voi käyttää Powershell moduulia `vmx-toolkit`. Sen tiedot selviävät (Githubista)(https://github.com/bottkars/vextoolkit).

Moduuli ladataan seuraavalla komennolla:

```powershell
install-Module vmxtoolkit
```
Latauksen jälkeen moduuli otetaan käyttöön komennolla:

```powerhell
Import-Module vmxtoolkit
```
> :bulb: Työasemissa allekirjoittamattomien powershell-skriptien suoritusta ei ole oletuksena sallittu. Jos asennus valittaa suorituskyky oikeuksista, ne voi muuttaa komennolla `Set-ExecutionPolicy -ExecutionPolicy RemoteSignet` ja kuitata muutoksen graafisesta käyttöliittymästä `yes`painikkeella.

Asennuksen Jälkeen ISE-editorin moduulit pitää päivittää `Refresh`painikkeella. Tämän jälkeen voi valita `vmxtoolkit`-moduulin ja tarkastella sen sisältämiä komentosovelmia (commandlet).