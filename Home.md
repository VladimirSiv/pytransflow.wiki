pytransflow is a simple library for record-level processing using flows of 
transformations defined as YAML files.

Some of the features pytransflow provides include:

- Define processing flows using YAML files
- Use all kinds of flow configurations to fine-tune the flow
- Leverage [pydantic](https://github.com/pydantic/pydantic)'s features for data validation
- Apply transformations only if defined condition is met
- Build your own library of transformations
- Use multiple input and output datasets
- Ignore specific errors during processing
- Set conditions for output datasets
- Track failed records
- Define flow fail scenarios
- Process records in parallel
- Use flow level variables

The following sections provide more details on how to use this library:

- [Getting Started](Getting-Started)
  - [Installation](Getting-Started#installation)
  - [Simple Flow](Getting-Started#simple-flow)
  - [Path Separator](Getting-Started#path-separator)
  - [Conditions](Getting-Started#conditions)
  - [Datasets](Getting-Started#datasets)
  - [Failed Record](Getting-Started#failed-records)
  - [Ignore Errors](Getting-Started#ignore-errors)
  - [Schema Validation](Getting-Started#schema-validation)
- [Flow Configuration](Flow-Configuration)
  - [Instant Fail](Flow-Configuration#instant-fail)
  - [Fail Scenarios](Flow-Configuration#fail-scenarios)
  - [Parallelization](Flow-Configuration#parallelization)
  - [Flow Variables](Flow-Configuration#flow-variables)
- [How It Works](How-It-Works)
- [Global Configuration](Global-Configuration)
- [Custom Transformations](Custom-Transformations)
- [Custom Evaluation](Custom-Evaluation)
- [Contributing](Contributing)
- [Next Steps](Next-Steps)

## Acknowledgment

I want to express my gratitude to Bas Van Kortenhof for sparking the idea
that led to this personal project. His work had a significant impact on both
my own work and the direction of my ideas in general, including this project.
Working alongside Bas was a rewarding experience, and I learned a great deal
from our collaboration.

I’d also like to thank my colleagues for our discussions on potential features
and their practicality within the library. The interchange of ideas and
feedback played a significant role in shaping the direction and functionality
of the features I implemented.

## License

MIT
