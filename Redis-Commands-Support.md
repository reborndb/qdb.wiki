We list all redis commands and mark supported one below. 

## Cluster

- [ ] [CLUSTER ADDSLOTS slot [slot ...]](http://redis.io/commands/cluster-addslots)
- [ ] [CLUSTER COUNT-FAILURE-REPORTS node-id](http://redis.io/commands/cluster-count-failure-reports)
- [ ] [CLUSTER COUNTKEYSINSLOT slot](http://redis.io/commands/cluster-countkeysinslot)
- [ ] [CLUSTER DELSLOTS slot [slot ...]](http://redis.io/commands/cluster-delslots)
- [ ] [CLUSTER FAILOVER [FORCE|TAKEOVER]](http://redis.io/commands/cluster-failover)
- [ ] [CLUSTER FORGET node-id](http://redis.io/commands/cluster-forget)
- [ ] [CLUSTER GETKEYSINSLOT slot count](http://redis.io/commands/cluster-getkeysinslot)
- [ ] [CLUSTER INFO](http://redis.io/commands/cluster-info)
- [ ] [CLUSTER KEYSLOT key](http://redis.io/commands/cluster-keyslot)
- [ ] [CLUSTER MEET ip port](http://redis.io/commands/cluster-meet)
- [ ] [CLUSTER NODES](http://redis.io/commands/cluster-nodes)
- [ ] [CLUSTER REPLICATE node-id](http://redis.io/commands/cluster-replicate)
- [ ] [CLUSTER RESET [HARD|SOFT]](http://redis.io/commands/cluster-reset)
- [ ] [CLUSTER SAVECONFIG](http://redis.io/commands/cluster-saveconfig)
- [ ] [CLUSTER SET-CONFIG-EPOCH config-epoch](http://redis.io/commands/cluster-set-config-epoch)
- [ ] [CLUSTER SETSLOT slot IMPORTING|MIGRATING|STABLE|NODE [node-id]](http://redis.io/commands/cluster-setslot)
- [ ] [CLUSTER SLAVES node-id](http://redis.io/commands/cluster-slaves)
- [ ] [CLUSTER SLOTS](http://redis.io/commands/cluster-slots)

## Connection

- [x] [AUTH password](http://redis.io/commands/auth)
- [x] [ECHO message](http://redis.io/commands/echo)
- [x] [PING](http://redis.io/commands/ping)
- [ ] [QUIT](http://redis.io/commands/quit)
- [x] [SELECT index](http://redis.io/commands/select)

## Generic

- [x] [DEL key [key ...]](http://redis.io/commands/del)
- [ ] [DUMP key](http://redis.io/commands/dump)
- [x] [EXISTS key](http://redis.io/commands/exists)
- [x] [EXPIRE key seconds](http://redis.io/commands/expire)
- [x] [EXPIREAT key timestamp](http://redis.io/commands/expireat)
- [ ] [KEYS pattern](http://redis.io/commands/keys)
- [ ] [MIGRATE host port key destination-db timeout [COPY] [REPLACE]](http://redis.io/commands/migrate)
- [ ] [MOVE key db](http://redis.io/commands/move)
- [ ] [OBJECT subcommand [arguments [arguments ...]]](http://redis.io/commands/object)
- [x] [PERSIST key](http://redis.io/commands/persist)
- [x] [PEXPIRE key milliseconds](http://redis.io/commands/pexpire)
- [x] [PEXPIREAT key milliseconds-timestamp](http://redis.io/commands/pexpireat)
- [x] [PTTL key](http://redis.io/commands/pttl)
- [ ] [RANDOMKEY](http://redis.io/commands/randomkey)
- [ ] [RENAME key newkey](http://redis.io/commands/rename)
- [ ] [RENAMENX key newkey](http://redis.io/commands/renamenx)
- [ ] [RESTORE key ttl serialized-value [REPLACE]](http://redis.io/commands/restore)
- [ ] [SCAN cursor [MATCH pattern] [COUNT count]](http://redis.io/commands/scan)
- [ ] [SORT key [BY pattern] [LIMIT offset count] [GET pattern [GET pattern ...]] [ASC|DESC] [ALPHA] [STORE destination]](http://redis.io/commands/sort)
- [x] [TTL key](http://redis.io/commands/ttl)
- [x] [TYPE key](http://redis.io/commands/type)
- [ ] [WAIT numslaves timeout](http://redis.io/commands/wait)

## Hash

- [x] [HDEL key field [field ...]](http://redis.io/commands/hdel)
- [x] [HEXISTS key field](http://redis.io/commands/hexists)
- [x] [HGET key field](http://redis.io/commands/hget)
- [x] [HGETALL key](http://redis.io/commands/hgetall)
- [x] [HINCRBY key field increment](http://redis.io/commands/hincrby)
- [x] [HINCRBYFLOAT key field increment](http://redis.io/commands/hincrbyfloat)
- [x] [HKEYS key](http://redis.io/commands/hkeys)
- [x] [HLEN key](http://redis.io/commands/hlen)
- [x] [HMGET key field [field ...]](http://redis.io/commands/hmget)
- [x] [HMSET key field value [field value ...]](http://redis.io/commands/hmset)
- [ ] [HSCAN key cursor [MATCH pattern] [COUNT count]](http://redis.io/commands/hscan)
- [x] [HSET key field value](http://redis.io/commands/hset)
- [x] [HSETNX key field value](http://redis.io/commands/hsetnx)
- [ ] [HSTRLEN key field](http://redis.io/commands/hstrlen)
- [x] [HVALS key](http://redis.io/commands/hvals)

## Hyperloglog

- [ ] [PFADD key element [element ...]](http://redis.io/commands/pfadd)
- [ ] [PFCOUNT key [key ...]](http://redis.io/commands/pfcount)
- [ ] [PFMERGE destkey sourcekey [sourcekey ...]](http://redis.io/commands/pfmerge)

## List

- [ ] [BLPOP key [key ...] timeout](http://redis.io/commands/blpop)
- [ ] [BRPOP key [key ...] timeout](http://redis.io/commands/brpop)
- [ ] [BRPOPLPUSH source destination timeout](http://redis.io/commands/brpoplpush)
- [ ] [LINDEX key index](http://redis.io/commands/lindex)
- [ ] [LINSERT key BEFORE|AFTER pivot value](http://redis.io/commands/linsert)
- [ ] [LLEN key](http://redis.io/commands/llen)
- [ ] [LPOP key](http://redis.io/commands/lpop)
- [ ] [LPUSH key value [value ...]](http://redis.io/commands/lpush)
- [ ] [LPUSHX key value](http://redis.io/commands/lpushx)
- [ ] [LRANGE key start stop](http://redis.io/commands/lrange)
- [ ] [LREM key count value](http://redis.io/commands/lrem)
- [ ] [LSET key index value](http://redis.io/commands/lset)
- [ ] [LTRIM key start stop](http://redis.io/commands/ltrim)
- [ ] [RPOP key](http://redis.io/commands/rpop)
- [ ] [RPOPLPUSH source destination](http://redis.io/commands/rpoplpush)
- [ ] [RPUSH key value [value ...]](http://redis.io/commands/rpush)
- [ ] [RPUSHX key value](http://redis.io/commands/rpushx)

## Pubsub

- [ ] [PSUBSCRIBE pattern [pattern ...]](http://redis.io/commands/psubscribe)
- [ ] [PUBLISH channel message](http://redis.io/commands/publish)
- [ ] [PUBSUB subcommand [argument [argument ...]]](http://redis.io/commands/pubsub)
- [ ] [PUNSUBSCRIBE [pattern [pattern ...]]](http://redis.io/commands/punsubscribe)
- [ ] [SUBSCRIBE channel [channel ...]](http://redis.io/commands/subscribe)
- [ ] [UNSUBSCRIBE [channel [channel ...]]](http://redis.io/commands/unsubscribe)

## Scripting

- [ ] [EVAL script numkeys key [key ...] arg [arg ...]](http://redis.io/commands/eval)
- [ ] [EVALSHA sha1 numkeys key [key ...] arg [arg ...]](http://redis.io/commands/evalsha)
- [ ] [SCRIPT EXISTS script [script ...]](http://redis.io/commands/script-exists)
- [ ] [SCRIPT FLUSH](http://redis.io/commands/script-flush)
- [ ] [SCRIPT KILL](http://redis.io/commands/script-kill)
- [ ] [SCRIPT LOAD script](http://redis.io/commands/script-load)

## Server

- [ ] [BGREWRITEAOF](http://redis.io/commands/bgrewriteaof)
- [ ] [BGSAVE](http://redis.io/commands/bgsave)
- [ ] [CLIENT GETNAME](http://redis.io/commands/client-getname)
- [ ] [CLIENT KILL [ip:port] [ID client-id] [TYPE normal|slave|pubsub] [ADDR ip:port] [SKIPME yes/no]](http://redis.io/commands/client-kill)
- [ ] [CLIENT LIST](http://redis.io/commands/client-list)
- [ ] [CLIENT PAUSE timeout](http://redis.io/commands/client-pause)
- [ ] [CLIENT SETNAME connection-name](http://redis.io/commands/client-setname)
- [ ] [COMMAND](http://redis.io/commands/command)
- [ ] [COMMAND COUNT](http://redis.io/commands/command-count)
- [ ] [COMMAND GETKEYS](http://redis.io/commands/command-getkeys)
- [ ] [COMMAND INFO command-name [command-name ...]](http://redis.io/commands/command-info)
- [ ] [CONFIG GET parameter](http://redis.io/commands/config-get)
- [ ] [CONFIG RESETSTAT](http://redis.io/commands/config-resetstat)
- [ ] [CONFIG REWRITE](http://redis.io/commands/config-rewrite)
- [ ] [CONFIG SET parameter value](http://redis.io/commands/config-set)
- [ ] [DBSIZE](http://redis.io/commands/dbsize)
- [ ] [DEBUG OBJECT key](http://redis.io/commands/debug-object)
- [ ] [DEBUG SEGFAULT](http://redis.io/commands/debug-segfault)
- [ ] [FLUSHALL](http://redis.io/commands/flushall)
- [ ] [FLUSHDB](http://redis.io/commands/flushdb)
- [ ] [INFO [section]](http://redis.io/commands/info)
- [ ] [LASTSAVE](http://redis.io/commands/lastsave)
- [ ] [MONITOR](http://redis.io/commands/monitor)
- [ ] [ROLE](http://redis.io/commands/role)
- [ ] [SAVE](http://redis.io/commands/save)
- [ ] [SHUTDOWN [NOSAVE] [SAVE]](http://redis.io/commands/shutdown)
- [ ] [SLAVEOF host port](http://redis.io/commands/slaveof)
- [ ] [SLOWLOG subcommand [argument]](http://redis.io/commands/slowlog)
- [ ] [SYNC](http://redis.io/commands/sync)
- [ ] [TIME](http://redis.io/commands/time)

## Set

- [ ] [SADD key member [member ...]](http://redis.io/commands/sadd)
- [ ] [SCARD key](http://redis.io/commands/scard)
- [ ] [SDIFF key [key ...]](http://redis.io/commands/sdiff)
- [ ] [SDIFFSTORE destination key [key ...]](http://redis.io/commands/sdiffstore)
- [ ] [SINTER key [key ...]](http://redis.io/commands/sinter)
- [ ] [SINTERSTORE destination key [key ...]](http://redis.io/commands/sinterstore)
- [ ] [SISMEMBER key member](http://redis.io/commands/sismember)
- [ ] [SMEMBERS key](http://redis.io/commands/smembers)
- [ ] [SMOVE source destination member](http://redis.io/commands/smove)
- [ ] [SPOP key [count]](http://redis.io/commands/spop)
- [ ] [SRANDMEMBER key [count]](http://redis.io/commands/srandmember)
- [ ] [SREM key member [member ...]](http://redis.io/commands/srem)
- [ ] [SSCAN key cursor [MATCH pattern] [COUNT count]](http://redis.io/commands/sscan)
- [ ] [SUNION key [key ...]](http://redis.io/commands/sunion)
- [ ] [SUNIONSTORE destination key [key ...]](http://redis.io/commands/sunionstore)

## Sorted_set

- [ ] [ZADD key [NX|XX] [CH] [INCR] score member [score member ...]](http://redis.io/commands/zadd)
- [ ] [ZCARD key](http://redis.io/commands/zcard)
- [ ] [ZCOUNT key min max](http://redis.io/commands/zcount)
- [ ] [ZINCRBY key increment member](http://redis.io/commands/zincrby)
- [ ] [ZINTERSTORE destination numkeys key [key ...] [WEIGHTS weight [weight ...]] [AGGREGATE SUM|MIN|MAX]](http://redis.io/commands/zinterstore)
- [ ] [ZLEXCOUNT key min max](http://redis.io/commands/zlexcount)
- [ ] [ZRANGE key start stop [WITHSCORES]](http://redis.io/commands/zrange)
- [ ] [ZRANGEBYLEX key min max [LIMIT offset count]](http://redis.io/commands/zrangebylex)
- [ ] [ZRANGEBYSCORE key min max [WITHSCORES] [LIMIT offset count]](http://redis.io/commands/zrangebyscore)
- [ ] [ZRANK key member](http://redis.io/commands/zrank)
- [ ] [ZREM key member [member ...]](http://redis.io/commands/zrem)
- [ ] [ZREMRANGEBYLEX key min max](http://redis.io/commands/zremrangebylex)
- [ ] [ZREMRANGEBYRANK key start stop](http://redis.io/commands/zremrangebyrank)
- [ ] [ZREMRANGEBYSCORE key min max](http://redis.io/commands/zremrangebyscore)
- [ ] [ZREVRANGE key start stop [WITHSCORES]](http://redis.io/commands/zrevrange)
- [ ] [ZREVRANGEBYLEX key max min [LIMIT offset count]](http://redis.io/commands/zrevrangebylex)
- [ ] [ZREVRANGEBYSCORE key max min [WITHSCORES] [LIMIT offset count]](http://redis.io/commands/zrevrangebyscore)
- [ ] [ZREVRANK key member](http://redis.io/commands/zrevrank)
- [ ] [ZSCAN key cursor [MATCH pattern] [COUNT count]](http://redis.io/commands/zscan)
- [ ] [ZSCORE key member](http://redis.io/commands/zscore)
- [ ] [ZUNIONSTORE destination numkeys key [key ...] [WEIGHTS weight [weight ...]] [AGGREGATE SUM|MIN|MAX]](http://redis.io/commands/zunionstore)

## String

- [ ] [APPEND key value](http://redis.io/commands/append)
- [ ] [BITCOUNT key [start end]](http://redis.io/commands/bitcount)
- [ ] [BITOP operation destkey key [key ...]](http://redis.io/commands/bitop)
- [ ] [BITPOS key bit [start] [end]](http://redis.io/commands/bitpos)
- [ ] [DECR key](http://redis.io/commands/decr)
- [ ] [DECRBY key decrement](http://redis.io/commands/decrby)
- [ ] [GET key](http://redis.io/commands/get)
- [ ] [GETBIT key offset](http://redis.io/commands/getbit)
- [ ] [GETRANGE key start end](http://redis.io/commands/getrange)
- [ ] [GETSET key value](http://redis.io/commands/getset)
- [ ] [INCR key](http://redis.io/commands/incr)
- [ ] [INCRBY key increment](http://redis.io/commands/incrby)
- [ ] [INCRBYFLOAT key increment](http://redis.io/commands/incrbyfloat)
- [ ] [MGET key [key ...]](http://redis.io/commands/mget)
- [ ] [MSET key value [key value ...]](http://redis.io/commands/mset)
- [ ] [MSETNX key value [key value ...]](http://redis.io/commands/msetnx)
- [ ] [PSETEX key milliseconds value](http://redis.io/commands/psetex)
- [ ] [SET key value [EX seconds] [PX milliseconds] [NX|XX]](http://redis.io/commands/set)
- [ ] [SETBIT key offset value](http://redis.io/commands/setbit)
- [ ] [SETEX key seconds value](http://redis.io/commands/setex)
- [ ] [SETNX key value](http://redis.io/commands/setnx)
- [ ] [SETRANGE key offset value](http://redis.io/commands/setrange)
- [ ] [STRLEN key](http://redis.io/commands/strlen)

## Transactions

- [ ] [DISCARD](http://redis.io/commands/discard)
- [ ] [EXEC](http://redis.io/commands/exec)
- [ ] [MULTI](http://redis.io/commands/multi)
- [ ] [UNWATCH](http://redis.io/commands/unwatch)
- [ ] [WATCH key [key ...]](http://redis.io/commands/watch)

ormation and statistics about the server
- [ ] [LASTSAVE](http://redis.io/commands/lastsave) Get the UNIX time stamp of the last successful save to disk
- [ ] [MONITOR](http://redis.io/commands/monitor) Listen for all requests received by the server in real time
- [x] [ROLE](http://redis.io/commands/role) Return the role of the instance in the context of replication
- [x] [SAVE](http://redis.io/commands/save) Synchronously save the dataset to disk
- [x] [SHUTDOWN [NOSAVE] [SAVE]](http://redis.io/commands/shutdown) Synchronously save the dataset to disk and then shut down the server
- [x] [SLAVEOF host port](http://redis.io/commands/slaveof) Make the server a slave of another instance, or promote it as master
- [ ] [SLOWLOG subcommand [argument]](http://redis.io/commands/slowlog) Manages the Redis slow queries log
- [x] [SYNC](http://redis.io/commands/sync) Internal command used for replication
- [ ] [TIME](http://redis.io/commands/time) Return the current server time

## Set

- [x] [SADD key member [member ...]](http://redis.io/commands/sadd) Add one or more members to a set
- [x] [SCARD key](http://redis.io/commands/scard) Get the number of members in a set
- [ ] [SDIFF key [key ...]](http://redis.io/commands/sdiff) Subtract multiple sets
- [ ] [SDIFFSTORE destination key [key ...]](http://redis.io/commands/sdiffstore) Subtract multiple sets and store the resulting set in a key
- [ ] [SINTER key [key ...]](http://redis.io/commands/sinter) Intersect multiple sets
- [ ] [SINTERSTORE destination key [key ...]](http://redis.io/commands/sinterstore) Intersect multiple sets and store the resulting set in a key
- [ ] [SISMEMBER key member](http://redis.io/commands/sismember) Determine if a given value is a member of a set
- [ ] [SMEMBERS key](http://redis.io/commands/smembers) Get all the members in a set
- [ ] [SMOVE source destination member](http://redis.io/commands/smove) Move a member from one set to another
- [ ] [SPOP key [count]](http://redis.io/commands/spop) Remove and return one or multiple random members from a set
- [ ] [SRANDMEMBER key [count]](http://redis.io/commands/srandmember) Get one or multiple random members from a set
- [ ] [SREM key member [member ...]](http://redis.io/commands/srem) Remove one or more members from a set
- [ ] [SSCAN key cursor [MATCH pattern] [COUNT count]](http://redis.io/commands/sscan) Incrementally iterate Set elements
- [ ] [SUNION key [key ...]](http://redis.io/commands/sunion) Add multiple sets
- [ ] [SUNIONSTORE destination key [key ...]](http://redis.io/commands/sunionstore) Add multiple sets and store the resulting set in a key

## Sorted_set

- [x] [ZADD key [NX|XX] [CH] [INCR] score member [score member ...]](http://redis.io/commands/zadd) Add one or more members to a sorted set, or update its score if it already exists
- [x] [ZCARD key](http://redis.io/commands/zcard) Get the number of members in a sorted set
- [x] [ZCOUNT key min max](http://redis.io/commands/zcount) Count the members in a sorted set with scores within the given values
- [x] [ZINCRBY key increment member](http://redis.io/commands/zincrby) Increment the score of a member in a sorted set
- [ ] [ZINTERSTORE destination numkeys key [key ...] [WEIGHTS weight [weight ...]] [AGGREGATE SUM|MIN|MAX]](http://redis.io/commands/zinterstore) Intersect multiple sorted sets and store the resulting sorted set in a new key
- [x] [ZLEXCOUNT key min max](http://redis.io/commands/zlexcount) Count the number of members in a sorted set between a given lexicographical range
- [x] [ZRANGE key start stop [WITHSCORES]](http://redis.io/commands/zrange) Return a range of members in a sorted set, by index
- [x] [ZRANGEBYLEX key min max [LIMIT offset count]](http://redis.io/commands/zrangebylex) Return a range of members in a sorted set, by lexicographical range
- [x] [ZRANGEBYSCORE key min max [WITHSCORES] [LIMIT offset count]](http://redis.io/commands/zrangebyscore) Return a range of members in a sorted set, by score
- [x] [ZRANK key member](http://redis.io/commands/zrank) Determine the index of a member in a sorted set
- [x] [ZREM key member [member ...]](http://redis.io/commands/zrem) Remove one or more members from a sorted set
- [x] [ZREMRANGEBYLEX key min max](http://redis.io/commands/zremrangebylex) Remove all members in a sorted set between the given lexicographical range
- [x] [ZREMRANGEBYRANK key start stop](http://redis.io/commands/zremrangebyrank) Remove all members in a sorted set within the given indexes
- [x] [ZREMRANGEBYSCORE key min max](http://redis.io/commands/zremrangebyscore) Remove all members in a sorted set within the given scores
- [x] [ZREVRANGE key start stop [WITHSCORES]](http://redis.io/commands/zrevrange) Return a range of members in a sorted set, by index, with scores ordered from high to low
- [x] [ZREVRANGEBYLEX key max min [LIMIT offset count]](http://redis.io/commands/zrevrangebylex) Return a range of members in a sorted set, by lexicographical range, ordered from higher to lower strings.
- [x] [ZREVRANGEBYSCORE key max min [WITHSCORES] [LIMIT offset count]](http://redis.io/commands/zrevrangebyscore) Return a range of members in a sorted set, by score, with scores ordered from high to low
- [x] [ZREVRANK key member](http://redis.io/commands/zrevrank) Determine the index of a member in a sorted set, with scores ordered from high to low
- [ ] [ZSCAN key cursor [MATCH pattern] [COUNT count]](http://redis.io/commands/zscan) Incrementally iterate sorted sets elements and associated scores
- [x] [ZSCORE key member](http://redis.io/commands/zscore) Get the score associated with the given member in a sorted set
- [ ] [ZUNIONSTORE destination numkeys key [key ...] [WEIGHTS weight [weight ...]] [AGGREGATE SUM|MIN|MAX]](http://redis.io/commands/zunionstore) Add multiple sorted sets and store the resulting sorted set in a new key

## String

- [ ] [APPEND key value](http://redis.io/commands/append) Append a value to a key
- [ ] [BITCOUNT key [start end]](http://redis.io/commands/bitcount) Count set bits in a string
- [ ] [BITOP operation destkey key [key ...]](http://redis.io/commands/bitop) Perform bitwise operations between strings
- [ ] [BITPOS key bit [start] [end]](http://redis.io/commands/bitpos) Find first bit set or clear in a string
- [ ] [DECR key](http://redis.io/commands/decr) Decrement the integer value of a key by one
- [ ] [DECRBY key decrement](http://redis.io/commands/decrby) Decrement the integer value of a key by the given number
- [ ] [GET key](http://redis.io/commands/get) Get the value of a key
- [ ] [GETBIT key offset](http://redis.io/commands/getbit) Returns the bit value at offset in the string value stored at key
- [ ] [GETRANGE key start end](http://redis.io/commands/getrange) Get a substring of the string stored at a key
- [ ] [GETSET key value](http://redis.io/commands/getset) Set the string value of a key and return its old value
- [ ] [INCR key](http://redis.io/commands/incr) Increment the integer value of a key by one
- [ ] [INCRBY key increment](http://redis.io/commands/incrby) Increment the integer value of a key by the given amount
- [ ] [INCRBYFLOAT key increment](http://redis.io/commands/incrbyfloat) Increment the float value of a key by the given amount
- [ ] [MGET key [key ...]](http://redis.io/commands/mget) Get the values of all the given keys
- [ ] [MSET key value [key value ...]](http://redis.io/commands/mset) Set multiple keys to multiple values
- [ ] [MSETNX key value [key value ...]](http://redis.io/commands/msetnx) Set multiple keys to multiple values, only if none of the keys exist
- [ ] [PSETEX key milliseconds value](http://redis.io/commands/psetex) Set the value and expiration in milliseconds of a key
- [ ] [SET key value [EX seconds] [PX milliseconds] [NX|XX]](http://redis.io/commands/set) Set the string value of a key
- [ ] [SETBIT key offset value](http://redis.io/commands/setbit) Sets or clears the bit at offset in the string value stored at key
- [ ] [SETEX key seconds value](http://redis.io/commands/setex) Set the value and expiration of a key
- [ ] [SETNX key value](http://redis.io/commands/setnx) Set the value of a key, only if the key does not exist
- [ ] [SETRANGE key offset value](http://redis.io/commands/setrange) Overwrite part of a string at key starting at the specified offset
- [ ] [STRLEN key](http://redis.io/commands/strlen) Get the length of the value stored in a key

## Transactions

- [ ] [DISCARD](http://redis.io/commands/discard) Discard all commands issued after MULTI
- [ ] [EXEC](http://redis.io/commands/exec) Execute all commands issued after MULTI
- [ ] [MULTI](http://redis.io/commands/multi) Mark the start of a transaction block
- [ ] [UNWATCH](http://redis.io/commands/unwatch) Forget about all watched keys
- [ ] [WATCH key [key ...]](http://redis.io/commands/watch) Watch the given keys to determine execution of the MULTI/EXEC block