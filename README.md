# integratieopdracht_enterprise_networking
Uitwerking van de integratieopdracht van hoofdstuk 11 bij het vak Enterprise Networking

## Opstellen van de VM's

De drie nodige VM's zijn aangemaakt op Proxmox met de meeste instellingen de default en voor de hardware zijn de contraints gekozen die zich bevonden in het opdrachtsbestand. 
Zie `docs/architecture/resource-budget.md` voor de gekozen grootte van geheugen, opslag en hoeveelheid cores.

De gekozen taal is Engels, met AZERTY-layout. De `edge01` heeft een aparte partitie voor de `home/` directory; de `media01` en `game01` hebben apartie partities voor `home/`, `var/` en `tmp/` directories. Deze laatste is de beste keuze om tegen te gaan dat een overvolle `tmp` folder zou zorgen voor problemen bij heel het systeem.

Er is gekozen voor geen desktop environment te nemen, en dus enkel met de CLI te werken. Dit zal beter zijn voor de performantie van de server dan een GUI te gebruiken.

De user `simon` is toegevoegd tot de sudo-groep en de volgende zaken zijn geinstalleerd geweest:
- sudo
- build-essential
- network-manager

De toegekende IP's van de VM's `edge01`, `media01` en `game01` zijn respectievelijk `10.20.27.110/16`, `10.20.27.112` en `10.20.27.112` door gebruik van `nmcli`.

### Login gegevens

De gegevens zijn voor alle aangemaakte VM's hetzelfde:
- username: simon
- password: root
