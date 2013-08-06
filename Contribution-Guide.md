Oh-my-fish is a community-driven framework and having a contribution guide will allow its code to grow homogeneously.

### Oh-my-fish standard

We follow fish shell's standards defined both on the [tutorial](http://fishshell.com/tutorial.html) and on the [documentation](http://fishshell.com/docs/current/), plus:

* 2 spaces used for indentation.
* Variables whose name are in uppercase are exported to the commands started by fish, while those in lowercase are not exported. This rule is not enforced by fish, but it is good coding practice to use casing to distinguish between exported and unexported variables. fish also uses several variables internally. Such variables are prefixed with the string __FISH or __fish. These should never be used by the user. Changing their value may break fish.

### Theme

When creating a new theme, don't forget to create a `README.md` file with an image and any other important information.