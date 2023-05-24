# Upgrading from 3.2.0 to 3.3.1

This guide applies to all publicly released 3.2.0 versions eg. 3.2.0, 3.2.1, etc.

## Check your Pylons to avoid item loss

In order to fix [this](https://github.com/jpw1991/chebs-necromancy/issues/100) I had to remove custom container sizes. This means if your pylons are filled to the brim, and you upgrade, you might lose stuff.

Just take everything out of them and put them somewhere else before upgrading, then you can put the items back. Or you can just upgrade if you don't care about potential item loss.

## Check your config settings

I have completely overhauled the config settings to permit completely custom creation options. For example if you want your skeletons to cost blueberries instead of bones, you can do that now. More details [here](https://github.com/jpw1991/chebs-necromancy/wiki/Configs#330-minion-cost-rules).

I recommend deleting your existing config file and going over it again.
