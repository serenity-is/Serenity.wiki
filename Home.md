# Welcome to the Serenity wiki!
This wiki is a community driven project to assist in the shared knowledge of the Serenity Platform. Here you can find just about any information you would like to, from friendly how-tos to a list of items that can be found in the platfrom. Keep in mind that this wiki is still in the early stages of creation so not all information can be found here. 

If you have something you would like to share feel free to create a page and share it wit the community!

## Tips And Tricks

### After updating packages, i got "Error: No select2/compat/query".

Serenity is not compatible with Select2 versions after 3.5.1.

Please use command below to revert Select2.js:

- Update-Package Select2.js -Version 3.5.1
