Project Nephos is composed of 3 distinct components.
* Its [backends]. They define how the project interacts with any persistent storage.
* Its [handlers]. They define each available function of the Project.
* The [orchestration]. That is the main recording process. It also implements the record->convert->upload pipeline.

Explanation of these components will have their own page.

All these components are glued together by the main `nephos.py` file. This is also available as the `nephos` bash command. 
`nephos.py` has only a few jobs currently:
1. Read and initialize config.
2. Import all the functionalities (handlers) and initialize.
3. The biggest one, start the orchestration server and block forever.

[backends]: https://github.com/AadityaNair/ProjectNephos/tree/py34-compatibility/ProjectNephos/backends
[handlers]: https://github.com/AadityaNair/ProjectNephos/tree/py34-compatibility/ProjectNephos/handlers
[orchestration]: https://github.com/AadityaNair/ProjectNephos/tree/py34-compatibility/ProjectNephos/orchestration