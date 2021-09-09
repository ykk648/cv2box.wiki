## Img

```

```

## Folder

``` py
from cv2box import FolderTools

if __name__ == '__main__':
    # init
    root_p = ''
    save_p = ''
    ft = FolderTools(root_p, save_p)

    # rename files in folder root_p by some patten
    ft.rename_folder_files('jpg', 'png')

    # random extract imgs from folder
    ft.extract_imgs_from_folder(30000)
    ft.extract_imgs_from_folder(img_num=30000, patten='*.png', random_flag=True)

    # clean root_p from save_p
    ft.clean_one_folder_from_another()
```

## Video

``` python

```