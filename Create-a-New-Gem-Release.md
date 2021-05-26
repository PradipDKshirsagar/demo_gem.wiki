### Please follow the below steps to create a new gem release:-

1. Merge all the necessary release changes to the master branch. Make sure that you have updated the `version.rb` and `Gemfile.lock` files.

2. Create a tag with an updated gem version.

### Example:-

Consider, we have to release a gem with having a version of 1.1.0.

We must have the updated `lib/mint_on_air/version.rb` as follow:-

```
   # frozen_string_literal: true

   module MintOnAir
      VERSION = '1.1.0'
   end
```
Execute the command `bundle` to update the `Gemfile.lock`.


To create a release tag with version 1.1.0, we have two options-
1. By command line.

    Execute the command to create a tag:-
    ```
     git tag -a v1.1.0 -m 'Changelog......'
    ```

    And push that tag to the remote git repository by the command:-
    ```
     git push origin v1.1.0
    ```
2. By Github UI.

   Click [here](https://github.com/mint-star/mint-onair-api/releases/new) to create a new release tag.

   By specifying the appropriate tag version, release title, and release description, you can create a new release of this gem.
