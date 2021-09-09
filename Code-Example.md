## Img

``` py
from cv2box import ImgTools

if __name__ == '__main__':
    # init
    img_p = ''
    root_p = '/workspace/data/waifu_anime/idx33_out_2'
    save_p = '/workspace/data/waifu_anime/idx33_out_2_512'
    it = ImgTools(root_p, save_p)
    
    # show image using opencv
    it.cv_show(img_p)

    # make img alpha channel all white
    it.alpha_channel_white()

    # remove alpha channel
    it.convert_2_3channel()

    # resize all imgs in one folder
    it.resize_folder_img(aim_size=(512, 512), channel=3)
    # generate pure color img , blue 255,0,0
    it.gen_pure_color_img(aim_size=(512, 512), color_=(0, 0, 255), save_path='')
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
from cv2box import VideoTools

if __name__ == '__main__':
    # init
    vp = ''
    vt = VideoTools(vp)
    vt_without_verbose_info = VideoTools(vp, verbose=False)

    # cv show the video, press 'q' or 'Exc' to exit
    vt.show_video_cv()

    # crop video from coordinate
    x, y, out_w, out_h = 550, 100, 1100, 1400
    vt.crop_video((x, y, out_w, out_h))

    # reverse crop video from left-top coordinate
    vt.reverse_crop_video('cropped and processed video path', (x, y), format='libx264rgb')

    # extract frame from video
    vt.video_2_frame()
    vt.video_2_frame(interval=10, out_path='')

    # concat different videos in time series
    vt.concat_multi_video('/workspace/85_cluster/home/user/Projects/decrease_training_length-master/output_temp')

    # change video codec to h264 for showing in browser like confluence
    vt.video_2_h264(inplace=True)

    # simple cut video, note that 'accurate' will re-encode video
    vt.cut_video('00:00:10', '00:00:15', accurate=True)

    # add text to video
    vt.add_text('fom teeth open epoch14', (100, 450), 20)

    # concat different videos in spatial aspect
    video_out_p = vt.video_concat('', concat_mode='hstack')

```