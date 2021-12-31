**ВНИМАНИЕ: <span style="color:red">Кастомный менеджер больше не используется. Используется встроенный менеждер Socket.io</span>**

Менеджер клиентов служит для управления подключенными вебсокет клиентами.

Функции Менеджера клиентов:
- Хранить пул подключенных клиентов
- Добавлять, удалять, изменять подключения клиентов в пуле
- Закрывать полключение клиента по запросу

## Пул клиентов

```typescript
export class ClientManager {

  pool: Client[] = []; // массив пула клиентов
  cleared: string[] = []; // массив токенов клиентов, кандидатов на принудительное завершение сессии
```
Пул содержит в себе сущности Client
```typescript
export interface Client {
  user: User; // данные юзера (никнейм, группа и т.д.)
  ws: WebSocket; // сокет клиента
  action?: { // данные телеметрии
    type: UserActionType;
    path?: string;
  };
}
```
## Добавление клиента в пул
```typescript
  add(client: Client) {
    this.pool.push(client);
    this.cleared.forEach((username: string) => {
      if (client.user.name == username) { // проверка клиента на присудствие в массиве cleared
        this.closeSession(username); // закрытие сессии
      }
    });
  }
```
## Удаление клиента из пула
```typescript
  remove(client: WebSocket) {
    new Promise<Client>((resolve: any, reject: any) => {
        this.pool.forEach((poolClient: Client) => { // проверка на существование клиента в пуле
          if (client == poolClient.ws) {
            resolve(poolClient);
          }
        });
    }).then((client: Client) => {
      Logger.log('error', `CM | Client ${client.user.name} removed`);
      this.pool.splice(this.pool.indexOf(client) , 1); // удаление сущности Client из пула
      Logger.log('error', this.pool);
    })
  }
```
## Обновление телеметрии клиента
```typescript
  updateClientAction(ws: WebSocket, action: any) {
    this.pool.forEach((client: Client, index: number) => {
      if (client.ws == ws) {
        this.pool[index].action = { type: action };
        this.sendall({ event: 'user-activity', msg: JSON.stringify({ user: client.user.name, action: action })})
      }
    });
  }
```