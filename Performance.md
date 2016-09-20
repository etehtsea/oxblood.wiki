[Pipelining benchmark](https://github.com/etehtsea/oxblood/blob/master/benchmarks/pipeline.rb) results:

MRI:

```
redis without: 5.77
redis with: 0.826
oxblood without: 4.265
oxblood with: 0.379
hiredis without: 4.242
hiredis with: 0.36
```

JRuby:

```
redis without: 5.815
redis with: 0.674
oxblood without: 4.263
oxblood with: 0.226
```

[Pooling benchmark](https://github.com/etehtsea/oxblood/blob/master/benchmarks/pool.rb) results:

JRuby:

```
redis-rb: 24.863
oxblood: 10.667
```