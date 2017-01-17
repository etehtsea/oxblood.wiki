[Pipelining benchmark](https://github.com/etehtsea/oxblood/blob/master/benchmarks/pipeline.rb) results:

CRuby 2.4.0:

```
redis without/with:   6.268/0.878
oxblood without/with: 4.693/0.437
hiredis without/with: 4.114/0.412
```

JRuby 9.1.7.0:

```
redis without/with:   6.245/0.960
oxblood without/with: 5.113/0.309
```

[Pooling benchmark](https://github.com/etehtsea/oxblood/blob/master/benchmarks/pool.rb) results:

JRuby:

```
redis-rb: 17.866
oxblood:   8.149
```