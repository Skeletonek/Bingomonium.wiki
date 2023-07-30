# Summary

Bingomonium can read any properly formatted text file saved with .bgo extension to create an interactive bingo. This page will help You explain how to create and edit .bgo file to make it properly readable for Bingomonium.

# Managing bingos

## Creating a bingo file

To properly create a bingo file you need to create a new text file **inside a "bingos" folder**. Save the created file with an **.bgo** extension, otherwise it will be not visible inside the app.

A **bingo file need to have 25 non-categorized entries** (lines) otherwise Bingomonium will fail to parse a file.

To understand how to create a valid entry, read the next chapter.

## Modifying a bingo file

**Every line is a one entry.**

You can assign an entry to a category to disable or enable generating some entries in a bingo. To assign an entry to a category start a line with a category name and end it with a "\\" character. If you want some entries to be available in a certain category, just assign them the same name. **You can't assign an entry to multiple categories.**

If you don't want to assign a entry to any category, simply start the line with "\\" character. This entry will always be enabled. This does not mean it will be always available in any generated bingo.

**Every line needs to contain a "\\" character.**

You can also **highlight** a certain text fragment using **"&"** character. Simply surround the to-be-highlighted fragment with an "&". The text will be highlighted in green.

Example entry should look like this:

`Acme\&Lorem ipsum& dolor sit amet`

This will generate a field as shown below:

![Screenshot_20230730_193101](https://github.com/Skeletonek/Bingomonium/assets/41450243/a222a136-8e9a-4335-a079-709727144444)

## Deleting a bingo file

If you want to delete a bingo file, simply go into "bingos" folder and delete the file.

# Formatting table

| Character | Description |
|-----------|-------------|
| \\ | It separates category name and entry name |
| & | It can highlight a certain text fragment in green |

