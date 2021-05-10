# Analyze your Angular bundle

1. `npm i -g webpack-bundle-analyzer`
2. In your Angular app, run `ng build --statsJson=true` (don’t use flag --prod).  you will get an additional file stats.json inside /www folder
3. Finally, run `webpack-bundle-analyzer ./www/stats.json` and your browser will pop up the page at localhost:8888.

![](https://i.imgur.com/R6f5PT6.png)
