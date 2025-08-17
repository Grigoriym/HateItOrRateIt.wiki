## TODOs

1. Create some sort of synchronization
2. Make the possibility to change the view type in the List (small tiles, big
   product tile)
3. ~~Kotest?~~ Jacoco is just fine
4. ~~Privacy Policy~~
5. ~~Day night theme selector~~
6. ~~Languages selector~~
7. ~~Stubs for debug analytics~~
8. ~~Check for app updates~~
9. StrictMode
10. Add version in settings

## Bugs

1. ~~Being in details, fast double click on back button -> empty screen~~ | Solved
   by using safeClick extensions function
2. ~~In the screen where we add a product, add couple of images, swipe to the first
   image, change configuration, we are moved to the last image~~ | Fixed by using
   firstRecomposition variable.
3. What happens with the page indicator in Pager if we add many images?
4. In add/details screen, click any textField, close keyboard, add image from
   gallery -> why the keyboard is shown?
5. ~~Bottom Nav Bar has some (8.dp) line at the top~~
6. DarkMode Preferences click area

## Codecov Graph
https://codecov.io/gh/Grigoriym/HateItOrRateIt/graphs/tree.svg?token=EPFJKZ1EJ7

## Learnings

1. No need to pass data to viewModel by hand. SavedStateHandle can do all the work
2. Android Navigation does not support nullable Long values. More info
   [here](https://developer.android.com/guide/navigation/use-graph/pass-data#supported_argument_types)
