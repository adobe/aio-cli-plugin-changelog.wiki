Loaders are responsible for loading data from GitHub.

Each loader is responsible for loading different types of data, as an example, pull request loader is responsible for loading pull request data, issue loader - for issue data. 

You can only choose one loader and declare it in the [configuration](https://github.com/adobe/aio-cli-plugin-changelog/wiki/Configuration).  
**NOTE**: Loader file name will be used as loader name in configuration

If you cannot find the loader that covers your needs, as an example: 
* loading data based on commit hashes
* loading data based on pull requests and issues at the same time
* etc

you can always create your own loader. See [Extension Points](https://github.com/adobe/aio-cli-plugin-changelog/wiki/Extension-Points#loaders)


All loaders **must** implement [`LoaderInterface`](https://github.com/adobe/adobe-changelog-generator/blob/master/src/api/loader-interface.js)  and be located under the `<project-folder>/src/loaders` folder.



#### Available loaders
| Name | Description
| ------------- | ------------- |
| [`pullrequest`](https://github.com/adobe/adobe-changelog-generator/blob/master/src/loaders/pullrequest.js) | responsible for loading pull requests data from Github |