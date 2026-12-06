# Revue des propositions AMR

Cet outil aide le laboratoire à relire les correspondances proposées par le
package R `AMR`. Le laboratoire prépare son catalogue et conserve ses décisions.

## Préparer le fichier Excel

Dans R, partez de votre `data.frame` `df` de libellés de laboratoire. Remplacez
`libelle` par le nom de la colonne à traiter. Les packages `AMR` et `writexl`
doivent être installés.

```r
df$proposition_amr <- as.character(AMR::as.mo(df$libelle))
writexl::write_xlsx(df, "propositions.xlsx")
```

Les codes générés par `as.mo()` sont des propositions à vérifier.
[Documentation d’AMR](https://amr-for-r.org/reference/as.mo.html) et
[documentation de `write_xlsx()`](https://docs.ropensci.org/writexl/reference/write_xlsx.html).

## Relire les propositions

1. Téléchargez [review.html](review.html) et ouvrez-le dans le navigateur. Le
   bouton **Essayer avec un exemple fictif** permet de voir le fonctionnement.
2. Cliquez sur **Ouvrir un catalogue Excel (.xlsx)** et choisissez votre fichier.
   Placez les en-têtes en première ligne du premier onglet. Dans la page,
   choisissez la colonne du libellé et celle de la proposition AMR. Les noms et
   l’ordre des colonnes sont libres.
3. Acceptez, corrigez ou marquez les cas incertains. Exportez vos décisions dans
   un fichier `.xlsx`. Pour reprendre la revue ailleurs, ouvrez le même
   catalogue, puis importez le fichier de décisions.

La page lit les fichiers sur votre ordinateur et fonctionne hors ligne. Pour la
revue, utilisez un catalogue de libellés de laboratoire sans données de patients.
