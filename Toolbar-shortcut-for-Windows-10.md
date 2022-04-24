# How to create a shortcut for your toolbar in Windows 10

Note that these instructions may not work without modifying some script execution permissions in Windows. I don't have instructions for that for the time being though.

## 1. Make a new text document.

To follow this guide precisely, this new document, the kanata.exe executable, and the configuration file should all be in the same folder.

![make-document](https://user-images.githubusercontent.com/6634136/164958018-85ad9554-30f6-41a8-a95c-4d6c3afc6b7d.png)

## 2. Rename it to start-kanata.bat. Click yes if you see the warning.

![rename-and-save](https://user-images.githubusercontent.com/6634136/164958068-9566dd4b-955e-4612-91ec-fdc2c7e30bf9.png)

## 3. Edit your document.

![edit](https://user-images.githubusercontent.com/6634136/164958110-3e32a536-e218-4798-a6bb-eed7329d616b.png)

![bat-content](https://user-images.githubusercontent.com/6634136/164958112-90f49c6f-e633-4228-ad5c-b9202ec22b4f.png)

Type `kanata.exe --cfg <config_file>`. Replace `<config_file>` with your file, in the example it's `jtroo.kbd`.
When done, save and close.

## 4. Make a shortcut.

![create-shortcut](https://user-images.githubusercontent.com/6634136/164958145-e95c2bda-71c5-4c42-b64e-58c125f42aad.png)

Rename it to anything you want. In the example the shortcut is renamed to `kanata`

## 5. Edit the properties of the shortcut

![edit-properties](https://user-images.githubusercontent.com/6634136/164958310-d71dc227-f782-4f9a-99cc-4cdb97d83913.png)

## 6. Prepend `cmd.exe /c ` to the current contents of the `Target:` field.

![add-cmd-c](https://user-images.githubusercontent.com/6634136/164958175-9eccfdc9-3c96-47c2-89d2-5a7cbf2236ab.png)

## 7. The `kanata` shortcut can now be dragged onto your toolbar.

![taskbar](https://user-images.githubusercontent.com/6634136/164958267-51adf1c8-66b0-4ccc-87ac-e9b954129d79.png)
