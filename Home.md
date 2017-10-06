# Welcome to the rdf-crowdsourced-quality-checker wiki!

## Architecture

- [Sequence Diagramm](https://drive.google.com/file/d/0B4egcZEKnBC_XzVaazNhcFctazA/view?usp=sharing)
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
Disambiguation-task123
    A EvaluationResult ;
    dcterms:created “2017-10-10”
    :result [ // We could use changeset vocab to hold this information
       sourceUrl: http://eiger-dev.ontos.com/resource/ens/iphone
       targetUrl: http://eiger-dev.ontos.com/resource/ens/iphoneXL
       Predicate: owl:sameAs
    ] // TODO Handle the case where no candidate target URI matches
```

## Todos

Are on [Trello](https://trello.com/c/cJqG1a03/5-d71-data-quality-assessment-services)

## Ideas

- Crowdsource RDF type of rack

- [Ressources](Ressources)

