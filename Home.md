Welcome to the LYCore wiki!

### Installation

Add `LYCore` lib to your existing project, simply add few lines to `Podfile`:

```rb
# at Podfile top
source 'https://github.com/blodely/LYSpecs.git' # private source
source 'https://github.com/CocoaPods/Specs.git'

# ... other configs

pod 'LYCore'
```

save `Podfile`, close project if it's opened, then run:

```bash
pod install
```

the end~

### How to use

this lib is designed to implement an user-interacted app core features.

including user persistence, custom configuration r/w, networking handling(through AFNetworking 3.2.0), etc.

```
---------------------------------------------------------------
              || LYCore
user login -> || import user model -> persist ->
              || LYApp singleton -> knows user logged-in
---------------------------------------------------------------

---------------------------------------------------------------
               || LYCore                       ||
restart app -> || read out persist LYApp ->    ||
               || check user login status      ||
               ||               ├------------------> logged-in
               ||               └------------------> none
---------------------------------------------------------------

```