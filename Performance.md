[Pipelining benchmark](https://github.com/etehtsea/oxblood/blob/master/benchmarks/pipeline.rb) results:

CRuby 2.4.0 / oxblood 0.1.0:

```
redis without/with:   6.268/0.878
oxblood without/with: 4.693/0.437
hiredis without/with: 4.114/0.412
```

JRuby 9.1.7.0 / oxblood 0.1.0:

```
redis without/with:   6.245/0.960
oxblood without/with: 5.113/0.309
```

[Pooling benchmark](https://github.com/etehtsea/oxblood/blob/master/benchmarks/pool.rb) results:

JRuby 9.1.7.0 / oxblood 0.1.0:

```
redis-rb: 17.866
oxblood:   8.149
```

[Serializer benchmark](https://github.com/etehtsea/oxblood/blob/master/benchmarks/serializer.rb) results:

CRuby 2.4.0 / oxblood 0.1.0:

```
redis-ruby    163.225k (± 6.6%) i/s -    815.556k in   5.017963s
   Oxblood    163.792k (± 6.6%) i/s -    816.588k in   5.016392s
```

JRuby 9.1.7.0 / oxblood 0.1.0:

```
redis-ruby    228.676k (± 4.5%) i/s -      1.148M in   5.030835s
   Oxblood    247.435k (± 4.7%) i/s -      1.239M in   5.020636s
```