# Week 1

* Review and agree tech choices
    * Code style
    * Frameworks/libraries
        * Frontend
        * Backend
        * Testing
        * Build
    * Node.js & ES2015 features to use
* Agree and document working procedure
* Create repo
* Add getting started guide doc
* Create and document folder structure
* Add testing framework, example test
* Start adding build scripts
    * start - script to start
    * lint+test+coverage - run tests and collect coverage
    * security - nsp check dependencies for vulnerabilities
    * build - any js build steps
    * minify - any js minification steps
* Setup initial continuous integration
    * Run lint, build & tests on commit
* Review Elastic Search data structure
    * Suggest improvements, changes, concerns
    * Document structure, reasoning
* Create initial plan for API routes
    * Document API routes (inputs/outputs)

# Week 2

* Create automated infrastructure deployment scripts
* Setup continuous deployment
    * Setup auto deploy to STAGING on build success
    * Setup promote build to LIVE environment
* Pull ALL HTML/CSS into main repo
    * Expose all pages as routes (placeholders) so Toby can work on tweaks in project
* Create simple API search route
    * Connect to elastic search
    * Submit query
    * Retrieve results
* Wire up (simple) search and main results page
    * Serve search page HTML (and assets)
    * Submit search query
    * Serve and display results on results page
* Propose solutions for client side pagination/filtering (AJAX & DOM updates)
    * Implement pagination for search results
* Nail down requirements and functionality for auto search results improvement

# Week 3+

* Implement remaining filtering options
* Implement single search result page
* Implement automated search improvement algo
