Loaders are responsible for loading data from GitHub.

Each loader is responsible for loading different types of data, as an example, pullrequest loader is responsible for loading pull request data, issue loader - for issue data. 

You can choose only one loaded and declare it in [configuration](https://github.com/adobe/aio-cli-plugin-changelog/wiki/Configuration).  
**NOTE**: Loader file name will be used as loader name in configuration

If you cannot find the loader that covers your needs, as an example: 
* loading data based on commit hashes
* loading data based on Pull requests and Issues at the same time
* etc

you can always create your own loader! See [Extention Points](https://github.com/adobe/aio-cli-plugin-changelog/wiki/Extension-Points#loaders)


All loaders **must** implement [`LoaderInterface`](https://github.com/adobe/adobe-changelog-generator/blob/master/src/api/loader-interface.js)  and be located in `<project-folder>/src/loaders` folder.



#### Avaliable loaders
| Name | Description
| ------------- | ------------- |
| [`pullrequest`](https://github.com/adobe/adobe-changelog-generator/blob/master/src/loaders/pullrequest.js) | responsible to load Pull Request data from Github |