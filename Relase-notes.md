# Release Notes


---
## Version 4.1.x (upcoming)
1. .....


<br />

## Version 4.1.3 (28-06-2019)
1. Improve exception mapping and handling in spymemcached provider [#88](../../issues/88).
1. Improve manual creation of SSMCacheManager [#84](../../issues/84). 
1. Upgrade jackson to 2.9.9 due to security vulnerabilities.
1. Upgrade xmemcached to 2.4.6.

<br />

## Version 4.1.2 (15-01-2019)
1. Upgrade jackson to 2.9.8 due to security vulnerabilities [#83](../../issues/83).

<br />

## Version 4.1.1 (22-10-2018)
1. Upgrade jackson to 2.8.11.2 due to security vulnerabilities.

<br />

## Version 4.1.0 (22-10-2018)
1. Support for caching annotations in interfaces [#80](../../issues/80).
1. Allow dynamically adding cache to cache manager [#78](../../issues/78).
1. Fix issue with passing muteExceptions flag [#77](../../issues/77).
1. Clarifications and improvements in javadoc [#75](../../issues/75), [#81](../../issues/81).
1. Upgrade xmemcached to 2.4.5.

<br />

## Version 4.0.0 (13-02-2018)
1. Support for java based configuration (AbstractSSMConfiguration) [#25](../../issues/25).
1. Improve exceptions handling in Spring Cache Abstraction integration layer [#65](../../issues/65) [#73](../../issues/73).
1. Change minimal Java version from 1.6 to 8.
1. Support integration with Spring Cache abstraction 5.0.x and 4.3.x.
1. Upgrade required (minimal) Spring version to 4.3.9 and Jackson to 2.8.9 [#64](../../issues/64).
1. Upgrade xmemcached to 2.4.0.
1. Upgrade spymemcached to 2.12.3.
1. Upgrade elasticache-java-cluster-client to 1.1.1.

<br />

## Version 3.6.1 (12-08-2016)
  1. Fix compatibility issue with Spring 4.3 Cache Abstraction [#61](../../issues/61).
  1. Accept disableCache settings [#48](../../issues/48).
  1. Fix runtime exceptions when cache is disabled [#50](../../issues/50).
  1. Add warning when collection parameter is used to generate key for non *MultiCache [#53](../../issues/53).
  1. Make cacheBase optional if only Spring Cache annotations are used [#52](../../issues/52), [#58](../../issues/58).  
  1. Update spymemcached to 2.12.1.
  1. Update xmemcached to 2.0.1. 
  1. Change junit to test dependency only [#47](../../issues/47).

<br />

## Version 3.6.0 (09-06-2015)

  1. Support objects greater than 1MB ([issue 38](https://github.com/ragnor/simple-spring-memcached/issues/38)).
  1. Disable SSM via property ([issue 39](https://github.com/ragnor/simple-spring-memcached/issues/39)).
  1. Support binary protocol in jmemcached-maven-plugin ([issue 40](https://github.com/ragnor/simple-spring-memcached/issues/40)).
  1. Fix cache name or alias as a prefix in key for @ReadThroughMultiCache ([issue 42](https://github.com/ragnor/simple-spring-memcached/issues/42)).
  1. Fix compatibility issue with Spring 4.1 Cache Abstraction ([issue 43](https://github.com/ragnor/simple-spring-memcached/issues/43)).
  1. Support building on Java 8 ([issue 46](https://github.com/ragnor/simple-spring-memcached/issues/46)).
  1. Update spymemcached to 2.11.7

<br />

## Version 3.5.0 (15-06-2014)
  1. Add new provider for AWS ElastiCache Cluster Client with memcached instances auto discovery feature.
  1. Fix NPE when using ssm.cache.disable=true and SSM as Spring Cache backend ([issue 35](https://github.com/ragnor/simple-spring-memcached/issues/35)).
  1. Expose native memcached client ([issue 36](https://github.com/ragnor/simple-spring-memcached/issues/36)).
  1. Remove one again redundant dependency to aspectjrt ([issue 31](https://github.com/ragnor/simple-spring-memcached/issues/31)).
  1. Update xmemcached to 2.0.0.
  1. Update spymemcached to 2.11.3.

<br />

## Version 3.4.0 (28-03-2014)
  1. Update jackson from 1.9.x to latest 2.3.x ([issue 28](https://github.com/ragnor/simple-spring-memcached/issues/28)).
  1. Custom json/jackson serializers are not called ([issue 29](https://github.com/ragnor/simple-spring-memcached/issues/29)).
  1. MetricCollector support for spymemcached ([issue 30](https://github.com/ragnor/simple-spring-memcached/issues/30)).
  1. Remove redundant dependency to aspectjrt ([issue 31](https://github.com/ragnor/simple-spring-memcached/issues/31)).
  1. Target execution method should not interrupt if memcached server is not reachable ([issue 32](https://github.com/ragnor/simple-spring-memcached/issues/32)).
  1. Update spymemcached to 2.10.6.
  1. Fix compatibility issue with Spring 4.0 Cache Abstraction.

<br />

## Version 3.3.0 (17-01-2014)
  1. Use cache name or alias as a prefix in key ([issue 21](https://github.com/ragnor/simple-spring-memcached/issues/21)).
  1. Unsorted results when using ReadThroughMultiCacheAdvice ([issue 23](https://github.com/ragnor/simple-spring-memcached/issues/23)).
  1. Support server weights for XMemcachedClientBuilder ([issue 24](https://github.com/ragnor/simple-spring-memcached/issues/24)).
  1. Update spymemcached to 2.10.4.
  1. Instead of Throwable catch Exception to avoid catching Error.

<br />

## Version 3.2.1 (27-09-2013)
  1. Incomplete results in ReadThroughMultiCache if memcached client times out ([issue 20](https://github.com/ragnor/simple-spring-memcached/issues/20)).
  1. Update spymemcached to 2.10.0.
  1. Update xmemcached to 1.4.2.

<br />

## Version 3.2.0 (26-06-2013)
  1. Extend spymemcached provider to support more settings from ConnectionFactoryBuilder.
  1. Extend xmemcached provider to support more settings from XMemcachedClientBuilder.
  1. Add connect timeout from CacheClientFactory for xmemcached ([issue 18](https://github.com/ragnor/simple-spring-memcached/issues/18))
  1. Update spymemcached to 2.9.0 and switch to official artifact that is now available in central repository in net.spy group.
  1. Remove deprecated classes.
  1. Integration of ssm with mvc spring application throws exception with jackson 1.7.1 ([issue 12](https://github.com/ragnor/simple-spring-memcached/issues/12)).
  1. Using @ReturnValueKeyProvider for an @UpdateSingleCache annotated method does not generate key properly ([issue 15](https://github.com/ragnor/simple-spring-memcached/issues/15)).
  1. Update xmemcached to 1.4.1.

<br />

## Version 3.1.0 (08-10-2012)
  1. Ability to order the cache advice ([issue 11](https://github.com/ragnor/simple-spring-memcached/issues/11)).
  1. Instead of default toString() use @CacheKeyMethod from superclass ([issue 8](https://github.com/ragnor/simple-spring-memcached/issues/8)).
  1. Update spymemcached to version 2.8.4 and deploy to central repository.
  1. Improve quality of SSM using Continuous Integration [Jenkins at CloudBees](https://ragnor.ci.cloudbees.com/).
  1. Maven plugin to run embedded memcached (jmemcached) in integration tests on Jenkins.

<br />

## Version 3.0.2 (07-08-2012)
  1. CacheFactory should be a DisposableBean to permit server shutdown ([issue 6](https://github.com/ragnor/simple-spring-memcached/issues/6)).

<br />

## Version 3.0.1 (31-07-2012)
  1. Remove log4j.property from simple-spring-memcached modue ([issue 5](https://github.com/ragnor/simple-spring-memcached/issues/5)).

<br />

## Version 3.0.0 (25-07-2012)
  1. Support a Spring 3.1 [Cache](http://static.springsource.org/spring/docs/3.1.x/javadoc-api/org/springframework/cache/Cache.html) / [CacheManager](http://static.springsource.org/spring/docs/3.1.x/javadoc-api/org/springframework/cache/CacheManager.html) implementation ([issue 3](https://github.com/ragnor/simple-spring-memcached/issues/3)).
  1. Providers (spymemcached and xmemcached) in separated modules ([issue 2](https://github.com/ragnor/simple-spring-memcached/issues/2)).
  1. Sample project [spring-cache-integration-test](http://code.google.com/p/simple-spring-memcached/source/browse/#svn%2Ftrunk%2Fspring-cache-integration-test) that shows how to use SSM as a Spring Cache backend.
  1. [Per method expiration time](Getting_Started#Custom_expiration_time.md) while using SSM as a backend for Spring 3.1 Cache.
  1. Custom default transcoder.
  1. Rewrite serialization logic, for each type: java, json or custom serialization can be used.
  1. In case of json serialization store information about serialized type.
  1. Remove dependency to external maven repositories, deploy spymemcached to central maven repo.

<br />

## Version 2.0.0 (16-04-2012)
  1. Cache key can be generated using several input method's parameters.
  1. [Counters support](http://code.google.com/p/simple-spring-memcached/wiki/Getting_Started#Counter_Annotations): increment, decrement, update (overwrite) and read.
  1. Inline parameter annotation, rather than an integer _keyIndex_, to identify the object that will provide the key.
  1. Support different memcached clients: [spymemcached](http://code.google.com/p/spymemcached/) and [xmemcached](http://code.google.com/p/xmemcached/).
  1. [Runtime memcached node switching](http://code.google.com/p/simple-spring-memcached/wiki/UserGuide#Runtime_node_switching). IPs of memcached servers can be modified in the fly without redeploying application.
  1. [Object can be serialized to json](http://code.google.com/p/simple-spring-memcached/wiki/UserGuide#Serialization), pluggable json transcoders mechanism configurable per class.
  1. [Cache zones](http://code.google.com/p/simple-spring-memcached/wiki/UserGuide#Cache_zone) - instead of one global cache many caches using different providers, servers and configuration can be defined.
  1. Integration with Spring 3.
  1. Order of missed keys are the same as order of input arguments in intercepted method.
  1. Extend [ReadThroughMultiCache](https://simple-spring-memcached.googlecode.com/svn/docs/2.0.0/apidocs/com/google/code/ssm/api/ReadThroughMultiCache.html) with options to:
    * generate cache key from result, objects from result will be added to cache not by concatenating method arguments but invoking  [CacheKeyMethod](https://simple-spring-memcached.googlecode.com/svn/docs/2.0.0/apidocs/com/google/code/ssm/api/CacheKeyMethod.html) on each object in result list
    * skip null values in result
    * add null values to cache under keys that don't occurred in result list.
  1. Extend [UpdateMultiCache](https://simple-spring-memcached.googlecode.com/svn/docs/2.0.0/apidocs/com/google/code/ssm/api/UpdateMultiCache.html) with options to:
    * add null values to cache under keys ([@ParameterValueKeyProvider](https://simple-spring-memcached.googlecode.com/svn/docs/2.0.0/apidocs/com/google/code/ssm/api/ParameterValueKeyProvider.html) + [@ReturnValueKeyProvider](https://simple-spring-memcached.googlecode.com/svn/docs/2.0.0/apidocs/com/google/code/ssm/api/ReturnValueKeyProvider.html)) \ ([@ParameterDataUpdateContent](https://simple-spring-memcached.googlecode.com/svn/docs/2.0.0/apidocs/com/google/code/ssm/api/ParameterDataUpdateContent.html) + [@ReturnDataUpdateContent](https://simple-spring-memcached.googlecode.com/svn/docs/2.0.0/apidocs/com/google/code/ssm/api/ReturnDataUpdateContent.html)).
  1. [Cache Disabling](http://code.google.com/p/simple-spring-memcached/wiki/UserGuide#Disabling_cache).