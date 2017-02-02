## Récupérer des fichiers créés dans un intervalle de dates:
`find . -type f -iname "*.zip" -newermt 2017-01-01 ! -newermt 2017-02-01 -print0 | tar -czvf backup.tar.gz --null -T -`