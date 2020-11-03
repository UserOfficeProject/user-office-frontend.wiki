## Update FieldConfig GraphQL fragment 
Add new section in FieldConfig fragment to the src/graphql/template/fragment.fieldConfig.graphql
This should correspond to fields you added in backend https://github.com/UserOfficeProject/user-office-backend/wiki/How-to-create-new-questionary-component
Example
```
  ... on IntervalConfig {
    units

    small_label
    required
    tooltip
  }
```

## Add new folder for your component
Create new folder in src/components/questionary/questionaryComponents where to keep all component files. e.g. `Interval`

## Create Definition
In the folder, you just created, create a new file e.g. IntervalDefinition.ts 
This file will be your component definition and it conforms with the `QuestionaryComponentDefinition` interface
Here are the field names and description the definition has

 Property | Type | Description 
 --- | :-- | :-- 
 dataType | DataType | The enum value from DataType 
 name | string | A human readable name 
 questionaryComponent | (props: BasicComponentProps) => JSX.Element \| null | The main component that is rendered in the questionary and visible by user 
 questionForm | () => FormComponent<Question> | A form used in administration panel to define a question (more on that below)  
 questionTemplateRelationForm | () => FormComponent<QuestionTemplateRelation> | A form used in administration panel to define a question template relation (more on that below) 
 answerRenderer | (props: { answer: Answer }) => JSX.Element \| null | Quick rendering of the answer  
 createYupValidationSchema | ((field: Answer) => object) \| null | Yup validation rules for the answer
 readonly | boolean;  | if true then no answer will be produced. This could be used for special or decorative components
 creatable | boolean;  | if true then the question can be added to a questionary
 icon | JSX.Element | The icon for component 

After specifying component definition you need to register it by adding the reference in the `registry` array in src/components/questionary/QuestionaryComponentRegistry.tsx
```
const registry = [
  booleanDefinition,
  dateDefinition,
  embellishmentDefinition,
...
  intervalDefinition,
];
```

## Create QuestionaryComponent
This is the main component shown in the questionary to the user to collect an answer.
Essentially component can be anything you want.
To communicate to the outside world the questionary component accepts props of type BasicComponentProps 
```
interface BasicComponentProps {
  answer: Answer;
  onComplete: (evt: React.ChangeEvent<any>, newValue: any) => void;
  touched: any;
  errors: any;
}
```
the `answer` is the object containing information all the data about the answer, including the question. This data type is generated on the server and is located in SDK in the client
call `onComplete` when the user enters the answer. This could be finishing entering text or selecting an option in the dropdown, etc. After calling `onComplete` the whole form will be re-rendered
touched and errors are properties coming from Formik, so you can use these to display errors or perform UI tweaks. You can read more about it here https://formik.org/docs/api/formik

## Create QuestionForm
This is the form used in the administration panel to render the form that configures question. 
Essentially component can be anything you want.
To communicate to the outside world the questionary component accepts props of type FormProps<Question>
```
interface FormProps<ValueObjectType> {
  field: ValueObjectType;
  template: Template;
  dispatch: React.Dispatch<Event>;
  closeMe: () => any;
} 
```
field is of type Question which contains data like question text, datatype, etc...
`template` an object containing whole template
`dispatch` could be used for more advanced communication to questionary engine. To save the question dispatch event 
```
dispatch({
            type: EventType.UPDATE_QUESTION_REQUESTED,
            payload: {
              field: { ...props.question, ...form },
            },
          }
```
closeMe - request window to be closed

You can have anything you like here but there are few React components to make constructing the form easier.

QuestionFormShell 
- a wrapper that wraps your content in formik form, 
- includes form buttons 
- dispatches save event when saving
- closes the window when done

Stub with placholders and see if everything renders so far