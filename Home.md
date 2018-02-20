# Elbum is a web photo album generator

## Usage

See the [README](https://github.com/jerith666/elbum/blob/dev/README.md) for usage instructions.

This page briefly documents ongoing development.

## Desired Features

1. Download full-resolution images
1. Show EXIF info
1. Support descriptions for albums and/or images
1. Show progress for loading images; see [[Helpful Technical Links#show-loading-progress-for-images]]
1. Save/restore scroll position when navigating in and out
   1. subalbum list out to parent album list
   1. thumbs out to album list
   1. full image out to thumbs
1. abandon white placeholder borders and `...`s for thumbnails

## Known Issues

1. sometimes aspect ratio mis-detected -- maybe when 'orientation' EXIF is present, but something more too?
   1. bad: [1](http://beta.mchenryfamily.org/pics/2017/2017/#October%2027-30%3A%20Pumpkin%20Parade%20%26%20More%20Halloween%20Prep/DSC_2387_Shu), [2](http://beta.mchenryfamily.org/pics/2017/2017/#October%2027-30%3A%20Pumpkin%20Parade%20%26%20More%20Halloween%20Prep/Z20171027_182901)
   1. good: [1](http://beta.mchenryfamily.org/pics/2017/2017/#May%2028%3A%20Margaret's%20Fifth%20Birthday/DSC_6786_E)
1. pinch-zoom misinterpreted as drag (in full image view)
1. momentum scrolling doesn't work on iOS
1. full image title & nav sometimes disappear: only after scrolling on thumbnail view?

## [[Helpful Technical Links]]