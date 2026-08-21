# AWS S3 eu-west-1 EDL

Liste publique de préfixes IP AWS pour le service **S3** dans la région
**eu-west-1**, destinée à être consommée comme External Dynamic List (EDL) par
un pare-feu Palo Alto Networks.

## URL de l'EDL

```text
https://hove-io.github.io/aws-s3-eu-west-1-edl/aws-s3-eu-west-1.txt
```

Le fichier contient un préfixe CIDR IPv4 par ligne, sans en-tête ni
commentaire. Les préfixes IPv6 sont volontairement exclus.

## Fonctionnement

Le workflow GitHub Actions :

1. télécharge la source officielle `https://ip-ranges.amazonaws.com/ip-ranges.json` ;
2. conserve uniquement `service == "S3"` et `region == "eu-west-1"` ;
3. trie et déduplique les préfixes IPv4 ;
4. publie le résultat avec GitHub Pages en HTTPS.

Il s'exécute à chaque modification du workflow, manuellement et toutes les six
heures. Les déploiements Pages ne créent pas de commit contenant le fichier
généré.

## Configuration Palo Alto

Créer une EDL de type **IP List** pointant vers l'URL ci-dessus. Pour HTTPS,
associer un **Certificate Profile** faisant confiance à la chaîne de
certification présentée par GitHub Pages.

L'intervalle de rafraîchissement de l'EDL est configuré côté Palo Alto ; une
mise à jour du fichier publié ne nécessite pas de commit de configuration du
pare-feu.

## Domaine personnalisé

Après préparation du DNS, GitHub Pages pourra être configuré avec un domaine
tel que `edl.hove.com`. GitHub gérera alors le certificat TLS du site.

## Source

Les données proviennent exclusivement de la liste publique AWS
[`ip-ranges.json`](https://ip-ranges.amazonaws.com/ip-ranges.json).
