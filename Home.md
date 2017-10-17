# Welcome to the rdf-crowdsourced-quality-checker wiki!

## Architecture

- [Sequence Diagramm](https://drive.google.com/file/d/0B4egcZEKnBC_XzVaazNhcFctazA/view?usp=sharing)
- [Pybossa](Pybossa)
- Collect Feedback in own datastore

### Task API output to the broker:

- URL to SPARQL endpoint
- graph
- Login:***

#### Entity Array

```json
[
    {
   "url": "http://eiger-dev.ontos.com/resource/ens/iphone",
        "confidence": 0.79
    },
    {
   "url": "http://eiger-dev.ontos.com/resource/ens/iphoneXL",
        "confidence": 0.78
    }
]
```

#### Disambiguation Result

```
sparqlEndpoint: URL to SPARQL endpoint
graph:
(Login:pwd)
url: Newly generated URI to be disambiguated in the CS-task
candidates: Entity array
[
    {
   "url": "http://eiger-dev.ontos.com/resource/ens/iphone",
        "confidence": 0.79
    },
    {
   "url": "http://eiger-dev.ontos.com/resource/ens/iphoneXL",
        "confidence": 0.78
    }
]

```

## Todos

Are on [Trello](https://trello.com/c/cJqG1a03/5-d71-data-quality-assessment-services)

## Ideas

- Crowdsource RDF type of rack

- [Ressources](Ressources)

