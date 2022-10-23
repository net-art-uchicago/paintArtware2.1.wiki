One of the most exiting things about working on Internet Artware (networked software art) is the ability to incorporate data from anywhere else on the Web. The Internet is full of interesting datasets it can be hard to know where to begin. Below are a few starting points for exploration and inspiration: 

# REST APIs

One way to incorporate data into an app is by requesting it from a 3rd party REST API (this is how we're grabbing [random dog images](https://github.com/net-art-uchicago/paintArtware2.1/blob/main/js/options/randomDog.js), specifically using [this REST API](https://dog.ceo/dog-api/)). There are loads of these sorts of APIs online, [apilist.fun](https://apilist.fun/) and [programmableweb.com](https://www.programmableweb.com/) are just a couple of sites which attempt to aggregate as many of them as they can. The Chicago city also has a REST API which gives us access to all sorts of city data at [data.cityofchicago.org](https://data.cityofchicago.org/)

# Downloadable datasets

Another way to work with external data is to download it from some source and include it in our code base itself. There are lots of places to find datasets online, one popular repository of data is [kaggle.com](https://www.kaggle.com/datasets), or checkout Jeremy Singer's [Data Is Plural](https://www.data-is-plural.com/) newsletter where he shares interesting datasets on a weekly basis (every single dataset he's shared in the newsletter previously can be found on [this spreadsheet](https://docs.google.com/spreadsheets/d/1wZhPLMCHKJvwOkP4juclhjFgqIY8fQFMemwKL2c64vk/edit#gid=0))

# Web Scrapers

Sometimes the data we want is out there on some website, but there's no "download" button nor is there a REST API to conveniently request the data from. When this is the case you can create a "web scraper", a little bit of JavaScript code which acts as a bot that goes out onto the Internet and downloads the data off the website you want. These typically need to be custom written to ensure you get only the data you want, organized the way you want (we'll discuss this if/when necessary)