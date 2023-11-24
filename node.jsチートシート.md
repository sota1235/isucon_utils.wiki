# redis clientの導入

```
npm i -S redis
```

その後、このファイルを配置しimportして使えばOK

```typescript
import { createClient } from 'redis'

const client = createClient().connect()

async function getFromCache<T>(key: string, getActual: () => Promise<T>): Promise<T> {
  const client = await redisClientPromise
  const data = await client.get(key as any)

  if (data) {
    return JSON.parse(data as string) as T
  }

  const actual = await getActual()

  if (actual) {
    await client.set(key as any, JSON.stringify(actual as any) as any)
  }

  return actual
}

async function updateCache<T>(key: string, data: T): Promise<void> {
  const client = await redisClientPromise
  await client.set(key as any, JSON.stringify(data) as any)
}

async function clearCache(key: string): Promise<void> {
  const client = await redisClientPromise
  await client.del(key as any)
}
```

備考: connection poolは考えなくていい [参考](https://zenn.dev/rik/articles/8dfe8e8139beec765933)