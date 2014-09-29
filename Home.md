The Savant Debian Package Management Plugin provides the ability to build Debian package files (.deb). The features of the plugin are also the public methods of the plugin class so you can refer to the JavaDoc (https://inversoft.github.io/savant-deb-plugin/index.html) for more information.

**LATEST VERSION: 0.2.0**

# Building a Debian Package

The **build** method on the plugin allows you to build Debian package files. There are a number of parameters you pass to this method and also a number of closure methods that you can call to control how the Debian package is built. Here are the parameters:

## Required Parameters

* to - (required) The output directory for the .deb file
* package - (required) The name of the package

## Option Parameters

* architecture - The architecture for the package. Default to **all**
* conflicts - The package(s) this package conflicts with
* depends - The list of dependent packages
* enhances The package(s) this package enhances
* homepage - The homepage for the package
* postInst - The location of the postInst script for the package
* postRm - The location of the postRm script for the package
* preDepends - The list of pre-dependencies for the package
* preInst - The location of the preInst script for the package
* preRm - The location of the preRm script for the package
* priority - The priority of the package
* provides - The features this package provides
* recommends - The list of packages this package recommends
* replaces - The package(s) this package replaces
* section - The section of the package
* suggests - The package(s) this package suggests

For more information on these parameters, consult the Debian package documentation here: https://www.debian.org/doc/manuals/debian-faq/ch-pkg_basics.en.html

## confFileSet

This method defines a FileSet that specifies the configuration files for the package. It takes these parameters:

* dir - (required) The directory on the local file system that is the base of the FileSet. The files in the FileSet are loaded from this directory.
* prefix - (optional) The prefix for the files in the FileSet when they are added to the package.
* mode - (optional) The Unix file mode for the files in the FileSet. This must be a Unix hex mask like **0x744**. This defaults to the mode of the files on the local file system.
* userName - (optional) The user name to use for the files in the FileSet. Defaults to the user name of the files on the local file system.
* groupName - (optional) The group name to use for the files in the FileSet. Defaults to the group of the files on the local file system.
* includePatterns - (optional) A list of regular expressions that reduce the files included in the FileSet. Only files that match the regular expression are included.
* excludePatterns - (optional) A list of regular expressions that reduce the files included in the FileSet. Files that match the regular expression are excluded.

Here is an example of using this method:

```groovy
confFileSet(dir: "src/scripts", prefix: "etc/init.d", mode: 0x744, userName: "root", groupName: "root", includePatterns: [~/.+\.sh/], excludePatterns: [~/do-not-ship\.sh/])
```

## description

This method sets the description of the package. It takes these parameters:

* synopsis - The synopsis of the package
* extended - The extended description of the package

Here is an example of using this method:

```groovy
description(synopsis: "Short description", extended: "Long description of the package")
```

### directory

This method includes an empty directory in the Debian package. It takes these parameters:

* name - (required) The name of the directory as it will exist in the package.
* mode - (optional) The Unix file mode for the directory in the package. This must be a Unix hex mask like **0x744**.
* userName - (optional) The user name for the directory in the package.
* groupName - (optional) The group name to the directory in the package.

Here is an example of using this method:

```groovy
directory(name: "usr/local/logs", mode: 0x744, userName: "root", groupName: "root")
```

### maintainer

This method defines the maintainer of the package. It takes these parameters:

* name - (optional) The name of the company or person that maintains the package.
* email - (optional) The email of the company or person that maintains the package.

Here is an example of using this method:

```groovy
maintainer(name: "Brian Pontarelli", email: "brian@inversoft.com")
```

### tarFileSet

This method defines a FileSet that contains the main files of the Debian Package. It takes these parameters:

* dir - (required) The directory on the local file system that is the base of the FileSet. The files in the FileSet are loaded from this directory.
* prefix - (optional) The prefix for the files in the FileSet when they are added to the package.
* mode - (optional) The Unix file mode for the files in the FileSet. This must be a Unix hex mask like **0x744**. This defaults to the mode of the files on the local file system.
* userName - (optional) The user name to use for the files in the FileSet. Defaults to the user name of the files on the local file system.
* groupName - (optional) The group name to use for the files in the FileSet. Defaults to the group of the files on the local file system.
* includePatterns - (optional) A list of regular expressions that reduce the files included in the FileSet. Only files that match the regular expression are included.
* excludePatterns - (optional) A list of regular expressions that reduce the files included in the FileSet. Files that match the regular expression are excluded.

Here is an example of using this method:

```groovy
tarFileSet(dir: "build/classes/main", prefix: "usr/local/my-cool-package", mode: 0x744, userName: "root", groupName: "root", includePatterns: [~/.+\.class/], excludePatterns: [~/.+do-not-ship\.class/])
```

### version

This method defines the version of the package. It takes these parameters:

* upstream - (required) The upstream version of the package.
* debian - (required) The Debian version of the package.

Here is an example of using this method:

```groovy
version(upstream: "3.0.0", debian: "1")
```


# Example

Here is a complete example of using this plugin to build a Debian package:

```groovy
    plugin.build(to: "build/packages", package: "my-cool-package", architecture: "x86",
        homepage: "http://www.inversoft.com", priority: "required", section: "web",
        preInst: "src/scripts/preinst", preRm: "src/scripts/prerm",
        postInst: "src/scripts/postinst", postRm: "src/scripts/postrm") {
      version(upstream: "3.0.0-M4", debian: "1")
      description(synopsis: "My Package rocks", extended: "This package rocks pretty hard. You really should use it.")
      maintainer(name: "Inversoft", email: "brian@inversoft.com")
      tarFileSet(dir: "build/distribution/", prefix: "usr/local/my-package")
      confFileSet(dir: "src/conf", prefix: "etc/init.d")
      directory(name: "usr/local/my-package/logs", mode: 0x755)
    }
```