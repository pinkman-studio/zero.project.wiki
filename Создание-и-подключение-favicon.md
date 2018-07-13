используем сервис https://realfavicongenerator.net/

1. Заливаем svg или пнг
2. Указываем отступы, фоны и название
3. Генерируем архив и код
4. Заливаем файлы из архива в `/markup/static/misc` и заменяем всё что там есть
5. В `/markup/layout/_head.pug` добавляем код 

```
  link(rel='apple-touch-icon', sizes='180x180', href='/apple-touch-icon.png')
  link(rel='icon', type='image/png', sizes='32x32', href='/favicon-32x32.png')
  link(rel='icon', type='image/png', sizes='16x16', href='/favicon-16x16.png')
  link(rel='manifest', href='/site.webmanifest')
  link(rel='mask-icon', href='/safari-pinned-tab.svg', color='#5bbad5')
  meta(name='msapplication-TileColor', content='#da532c')
  meta(name='theme-color', content='#ffffff')
```