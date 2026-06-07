# Livrable 4 : Bonus Natif

## 1. Traces d'appels natifs (frida-trace)
*Collez les traces d'appels à open/access/stat identifiés avec `frida-trace` :*
```text
[Collez les traces de logs frida-trace ici]
```

## 2. Hook Java ou script Frida de contournement natif
*Indiquez la commande d'adaptation Java watch/set return ou le script Frida natif utilisé pour désactiver les checks natifs :*
```text
# Exemple d'adaptation Java watch:
android hooking watch class com.example.RootCheck
android hooking set return_value com.example.RootCheck isRooted false

# Ou code de script de bypass natif injecté :
[Votre script ou configuration]
```
