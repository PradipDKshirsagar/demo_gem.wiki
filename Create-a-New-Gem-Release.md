### Please follow the following steps to create a new gem release:-

1. Merge all the necessary release changes to the master branch. Make sure that you have updated the `version.rb` and `Gemfile.lock` files.

2. Create a tag with an updated gem version.

### Example:-

Consider we have to release a gem with having a version of 1.1.0.

We must have the updated `lib/mint_on_air/version.rb` as follow:-

```
   # frozen_string_literal: true

   module MintOnAir
      VERSION = '1.1.0'
   end
```
Execute the command `bundle` to update the `Gemfile.lock`.


Now, To create a release tag with version 1.1.0 execute the command:-
```
   git tag -a v1.1.0 -m 'Changelog......'
```

And now push that tag to the remote git repository by command:-
```
   git push origin v1.1.0
```

