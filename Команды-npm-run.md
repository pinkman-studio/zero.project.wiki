`npm run dev` - алиас для tars dev -s

`npm run comp -- componentName` - создает компонент на основе `components/component.json`

`npm run page -- pageName` - создает страницу на основе `pages/_template.pug`



`npm run build` - создает билд статики в ветке build
```
1) git push && git checkout build && git merge origin/master --no-edit && npm i
2) tars build -m && git add . && git commit -m 'build'
3) git push origin build && git checkout master
```
> пушит изменения, переходит на ветку build (ее надо создать вручную), мержится в сайлент режиме с мастером, билдит минифицированную версию, коммитит ее в build с коммит мессаджем 'build', пушит ее на origin, возвращается в мастер