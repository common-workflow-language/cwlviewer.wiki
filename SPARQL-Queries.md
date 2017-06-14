# CWL SPARQL Query Design

## Context
```
PREFIX cwl: <https://w3id.org/cwl/cwl#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX sld: <https://w3id.org/cwl/salad#>
PREFIX Workflow: <https://w3id.org/cwl/cwl#Workflow/>
```

## Inputs
```
SELECT ?input ?type ?label ?doc ?default
WHERE {
    ?wf rdf:type cwl:Workflow .
    ?wf cwl:inputs ?input .
    OPTIONAL { ?input sld:type ?type }
    OPTIONAL { ?input sld:label ?label }
    OPTIONAL { ?input sld:doc ?doc }
}
```

## Outputs
```
SELECT ?output ?type ?src ?label ?doc
WHERE {
    ?wf rdf:type cwl:Workflow .
    ?wf cwl:outputs ?output .
    OPTIONAL { ?output cwl:outputSource ?src }
    OPTIONAL { ?output sld:type ?type }
    OPTIONAL { ?output sld:label ?label }
    OPTIONAL { ?output sld:doc ?doc }
}
```

## Steps
```
SELECT ?step ?run ?runtype ?label ?doc ?stepinput ?src
WHERE {
    ?wf Workflow:steps ?step .
    ?step cwl:run ?run .
    ?run rdf:type ?runtype .
    OPTIONAL { 
        ?step cwl:in ?stepinput .
        ?stepinput cwl:source ?src
    }
    OPTIONAL { ?run sld:label ?label }
    OPTIONAL { ?run sld:doc ?doc }
}
```