## Update field config Graphql query
Add new FieldConfig fragment to the src/graphql/template/fragment.fieldConfig.graphql e.g.
```
  ... on IntervalConfig {
    units

    small_label
    required
    tooltip
  }
```

## Add new folder 
Create new folder in src/components/questionary/questionaryComponents for your component e.g. `Interval`

## Create Definition
create new file e.g. IntervalDefinition.ts for keeping the component definition
add the definition to registry by adding it to the registry array in src/components/questionary/QuestionaryComponentRegistry.tsx

## Create QuestionTemplateRelationIntervalForm
Contains Formik form for configs
Stub with placholders and see if everything renders so far