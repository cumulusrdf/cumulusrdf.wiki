# Dictionaries

The use of dictionaries is a common practice among applications performing on huge RDF datasets.
CumulusRDF comes with two different kinds of dictionaries: String and Value dictionaries.
The following diagram illustrates classes that, at the moment, compose the CumulusRDF dictionary framework.

![https://cumulusrdf.googlecode.com/svn/wiki/diagrams/dictionaries.png](https://cumulusrdf.googlecode.com/svn/wiki/diagrams/dictionaries.png)

# Value dictionaries

Dictionaries that associate an identifier (i.e. a byte array) with  a Value, that is, a literal, a blank node or a URI.
These are also called "Top level" dictionaries because they are directly used by CumulusRDF core classes (e.g. Store, Schema).
As you can see from the diagram, their contract is specified in ITopLevelDictionary. As suggested by the name, this is the interface that all front-level dictionaries must implement.

# String dictionaries

A String dictionary, as the name suggests, associates an identifier (i.e. a byte array) with a string.
String dictionaries, in CumulusRDF, are also referred as "nested" dictionaries because they are not supposed to be directly used in core classes.
Instead, a String dictionary can be a nested member of a dictionary chain, that is, can be used within top Level dictionaries.

# Decorator behaviour
Looking at the diagram above you can see some dictionary is associated with a `<<Decorator>>` stereotype. This kind of dictionary is not supposed to be used alone because it simply adds some kind of behaviour around another dictionary (the decoratee) that must be injected at creation time.

## A special decorator implementation: cache dictionaries
Both Value and String dictionaries have a special implementation (CacheStringDictionary and CacheValueDictionary) that adds caching capability to other dictionaries.
Without those decorators, each time an identifier or a values is requested it would lead to an I/O operation therefore impacting negatively response times.

The most important thing about cache dictionaries is about the scope of things (identifiers and values) they are supposed to manage. As explained before, a top level dictionary can use, behind the scenes, a moreless complex chain of nested dictionaries. Some of them could be further cache dictionaries with a different configuration. That's the main reason why a cache dictionary must declare a scope, otherwise evrything would cache everything.
Let's take the default CumulusRDF dictionary:

```
return new CacheValueDictionary(
		new KnownURIsDictionary(
				new ThreeTieredValueDictionary(
						new CacheStringDictionary(
								new PersistentStringDictionary("DICT_NAMESPACES"),
						1000,
						false),
				new CacheStringDictionary(
						new PersistentStringDictionary("DICT_LOCALNAMES"),
						1000,
						false),
				new CacheValueDictionary(
						new TransientValueDictionary(
								new PersistentValueDictionary(), 1000),
						50000,
						true))),
2000,
true);
```

as you can see here we have 4 cache dictionaries. If, for example, the first top level cache dictionary wouldn't declare a (restrictive) scope, it would cache all values / identifiers coming from the chain, therefore making unuseful the other nested cache dictionaries.

Having said that, a cache dictionary can declared two scopes:

  * First level: cache only identifiers / values coming from its direct decoratee;
  * Cumulative: cache everything.

Still on the example above, you can see the top level cache is defined with a first level scope (the boolean argument in the constructor) while the nested caches are declared as cumulatives.

# Available dictionaries

## Available value dictionaries

#### _edu.kit.aifb.cumulus.store.dict.impl.value.CacheValueDictionary_

As explained in the previous section, a cache dictionary is a decorator of another dictionary, which adds (in-memory) caching behaviour.
This specific implementation decorates value dictionaries.

#### _edu.kit.aifb.cumulus.store.dict.impl.value.PersistentValueDictionary_

This dictionary persists identifiers and values in two bidirectional (byte[.md](.md) `<-->` Value) indexes: SO (Subject and Objects) and P(redicates).

#### _edu.kit.aifb.cumulus.store.dict.impl.string.TransientValueDictionary_

A dictionary that, in general, doesn't use any kind of persistence. Identifiers are generated on the fly directly using the byte array of the "stringified" value.
This dictionary, avoiding any I/O operation, performs very well. The drawback is that generated identifiers are not fixed (in terms of length) and
therefore long values lead to long identifiers. Usually such kind of huge values are literals so this dictionary allows to inject another dictionary for handling those specific cases.
Basically it is possible to define a threshold (which defaults to 1K) and another dictionary (most probably a dictionary that generates fixed-length identifiers) that will manage values bigger than that threshold.

#### _edu.kit.aifb.cumulus.store.dict.impl.value.KnownURIsDictionary_

This dictionary persists, in a single bidirectional index, URIs that belongs to a predefined sets of namespaces.
The other kind of values are managed by another (decorated) dictionary that can be injected.
In case no namespace is defined, the set of managed prefixes defaults to

  * Dublin Core elements (http://purl.org/dc/elements/1.1/);
  * Dublin Core Metadata Initiative Metadata Terms (http://purl.org/dc/terms/)
  * Description of a Project (DOAP) vocabulary (http://usefulinc.com/ns/doap#)
  * Evaluation and Report Language (EARL) 1.0 Schema (http://www.w3.org/ns/earl#)
  * Friend of a friend vocabulary (http://xmlns.com/foaf/0.1/)
  * OWL Web Ontology Language (http://www.w3.org/2002/07/owl#)
  * Resource Description Framework vocabulary (http://www.w3.org/1999/02/22-rdf-syntax-ns#)
  * RDF Vocabulary Description Language 1.0: RDF Schema (http://www.w3.org/2000/01/rdf-schema#)
  * Simple Knowledge Organization System (http://www.w3.org/2004/02/skos/core#)

This dictionary is usually decorated with a first-level cache, in order to have all resources, belonging to a given set of namespaces, cached separately.

#### _edu.kit.aifb.cumulus.store.dict.impl.value.ThreeTieredValueDictionary_

This is the most complex dictionary currently available in CumulusRDF. It tries to create a good compromise between transient and persistent dictionaries by adopting specific strategies for each kind of resources.
Specifically:

  * URI are split between local names and namespaces. Both of them are managed by two dedicated PersistentStringDictionary;
  * Blank nodes and short literals are managed by a TransientValueDictionary so here we don't have any I/O operation involved;
  * Long literals (literals longer than a predefined threshold) are managed by a PersistentValueDictionary which generates fixed-length identifiers.

The following diagram illustrates the structure of the default dictionary.

![https://cumulusrdf.googlecode.com/svn/wiki/diagrams/default_dictionary.png](https://cumulusrdf.googlecode.com/svn/wiki/diagrams/default_dictionary.png)

## Available string dictionaries

#### _edu.kit.aifb.cumulus.store.dict.impl.string.PersistentStringDictionary_

This is the most simple dictionary: it persists identifiers and (string) values in a single bidirectional index (byte[.md](.md) `<-->` String)

#### _edu.kit.aifb.cumulus.store.dict.impl.string.CacheStringDictionary_

As explained in the previous section, a cache dictionary is a decorator of another dictionary, which adds (in-memory) caching behaviour.
This specific implementation can decorate only string dictionaries.

## Default dictionary
CumulusRDF 1.1.x comes with a predefined dictionary which consists in a complex chain that tries to get the best from each implementation described above.

Briefly
  * A first level cache (_CacheValueDictionary_) is used to collect a set of predefined well-known URIs (KnownURIsDictionary)
  * Other values are managed by means of ThreeTieredValueDictionary, specifically:
    * URI are split between local names and namespaces. Both of them are managed by two dedicated PersistentStringDictionary instances decorated with a first level CacheStringDictionary;
    * Blank nodes and short literals are managed by a TransientValueDictionary so here we don't have any I/O operation involved; such values are collected by a cumulative cache (CacheValueDictionary)
    * Long literals (literals longer than a predefined threshold) are managed by a PersistentValueDictionary which generates fixed-length identifiers.

# Extending CumulusRDF: the dict framework
If the current dictionary catalog doesn't fit your specific needs you can always create a new implementation using preexisting classes / interfaces.

First you should keep in mind these three packages

_edu.kit.aifb.cumulus.store.dict_: dictionary interfaces and supertype layers;
_edu.kit.aifb.cumulus.store.dict.impl.string_: string dictionaries;
_edu.kit.aifb.cumulus.store.dict.impl.value_: value dictionaries.

Of course, your classes doesn't need to be in those packages (BTW, we welcome any kind of contribution so if you think your implementation can be reused, feel free to ping us on devlist). Depending on what are your needs, you could extends

  * classes in dict package, which provides very generic and basic behaviour;
  * classes in string / value packages, in order to add specific behaviour to already existsing dictionaries;