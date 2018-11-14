# 1. Zingo - 
Set of tools in the workflow of Building a Source, managing the feeds for the sources, and retreival of data in different formats.
Below are the domain models and actions

### Domain Models
    * Source
        [subject to change]: Source objects are an abstraction of online news media websites like CNN or ESPN. 
        later we would like to extend this feature to File listings hosted on a web server.
    * Feeds
        Sources publish feeds in many categories
    * Categories
        Domain modelling of feeds by concepts, ex: Environment, Sports, Top News...
    * Filters and Taxonomy
        [Needs more definition]: Concepts and Queries 

### Domain Actions
    * Crawling
        A scheduler bot which crawls the registered sources periodically
    * Parsing
        Parses the content from the sources after the crawling
    * Syndicate
        Keeps the Sources updated
    * Issues
       A work flow annotation that needs manual intervention for resolution
    * Cache

### Application Models
    * Appname
    * User
    * Group
    * output = rss/atom/csv/json
  
# 2. Lingo - 