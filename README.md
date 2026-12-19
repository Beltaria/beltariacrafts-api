# beltariacrafts-api — dépôt Maven

Ce dépôt **ne contient pas de code source**. C'est un dépôt Maven servi par
`raw.githubusercontent`, qui publie l'API de BeltariaCrafts pour que d'autres
plugins (le fork Essentials pour `/condense`) compilent contre elle sans
construire BeltariaCrafts.

Les versions sont publiées par le workflow de release de BeltariaCrafts à chaque
tag `v*` (ou à la main, voir le README de BeltariaCrafts). Une version publiée ne
se réécrit jamais.

## Utiliser l'API

Les classes de `fr.beltaria:crafts-api` sont livrées dans `BeltariaCrafts.jar` :
la déclarer en `compileOnly` (Gradle) ou `provided` (Maven), et mettre
`BeltariaCrafts` en `softdepend`. Le détail de l'API est dans le README de
BeltariaCrafts.

**Gradle** (Kotlin DSL)

```kotlin
repositories {
    maven("https://raw.githubusercontent.com/Beltaria/beltariacrafts-api/main/") {
        content { includeGroup("fr.beltaria") }
    }
}
```

**Maven**

```xml
<repository>
    <id>beltaria-crafts-api</id>
    <url>https://raw.githubusercontent.com/Beltaria/beltariacrafts-api/main/</url>
</repository>
```
