Наблюдатель служит для отслеживания изменений в директории с текстовымим файлами логов. Путь к директории находится в конфигурацонном файле `.env` в строке `LOGS_PATH='/lars/log/2020/09'`

##№ Инициализация наблюдателя

Наблюдатель объявлен в `src/shared/constants`
```typescript
export const watcher = new Watcher();
```
Функция запуска наблюдателя объявлена и определена в `src/shared/functions`
```typescript
import { parser, watcher } from './constants';
export const watch = (): void => {
  watcher.result$.subscribe((buffer: Buffer) => {
    parser.parse(buffer).forEach((line: LogLine) => {
      let ln = new LOG_LINE(line);
      ln.save();
    })
  }, (err) => { Logger.log('error', err) });
}
```
Импортирована и инициализированна в `src/Server.ts`
```typescript
import { watch } from '@shared/functions';
watch();
```
## Обзор функций наблюдателя
Ниже описан разбор объектов наблюдателя.
### Последний файл в директории
Объект `Observable`. Возвращает `string` c имененм файла.
```typescript
  public lastFile$: Observable<string> = new Observable((subscriber) => {
              fs.readdir(path.join(__dirname, `./log/${new Date().getFullYear()}/09`), (err: any, files: string[]) => {
              if (err) {
                subscriber.error('Cant scan directory');
                Logger.log('error', 'Cant scan directory', err);
              } else {
                subscriber.next(files[files.length]);
              };
            });
        });
```
### Отслеживание изменений в директории логов при помощи [chokidar](https://github.com/paulmillr/chokidar)
```typescript
  public result$: Observable<Buffer>;
  public watcher: any = chokidar.watch(process.env.LOGS_PATH!, {
    ignored: /(^|[\/\\])\../,
    persistent: true
  });
```
### Выделение последней записанной строки в текстовом файле лога
Объект `Observable`. Возвращает `Buffer`.
````typescript
  constructor() {
    this.result$ = new Observable<Buffer>((subscriber) => {
      if (this.watcher) {
        this.watcher.on('change', ( filepath: string ) => {
          fs.readFile(path.resolve(process.cwd(), filepath), (err, buffer: Buffer) => {
            if (err) {
              Logger.log('error', err)
            } else {
              const delim = Buffer.from('\n');
              const splited = bufferSplit(buffer, delim);
              subscriber.next(splited[splited.length - 2]);
            }
          });
        });
      }
    });
  }
}
```