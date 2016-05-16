## Feld anlegen in tl_gallery_creator_pictures
Legen Sie ein in system/modules ein neues Verzeichnis an z.B. my_gallery_creator. Darin packen Sie folgende Verzeichnisstruktur:
my_gallery_creator
   dca
      tl_gallery_creator_pictures.php
   config
      config.php
   classes
      GalleryCreatorHooks.php

In die config.php schreiben Sie folgenden Code, um den Hook zu aktivieren.
`
     
     <?php
     $GLOBALS['TL_HOOKS']['galleryCreatorImagePostInsert'][] = array('MCupic\GalleryCreator\GalleryCreatorHooks',    'postInsert');


`
    


In die GalleryCreatorHooks.php kommt folgender Code:

`

    <?php    
    namespace MCupic\GalleryCreator;
    
    
    class GalleryCreatorHooks
    {
    
        /**
         * galleryCreatorImagePostInsert-Hook
         * Store Exif data in tl_gallery_creator_pictures
         * @param $id
         */
        public function postInsert($id)
        {
            $objPicture = \GalleryCreatorPicturesModel::findByPk($id);
            if ($objPicture !== null)
            {
                $objFile = \FilesModel::findByUuid($objPicture->uuid);
                if ($objFile !== null)
                {
                    if (is_file(TL_ROOT . '/' . $objFile->path))
                    {
                        $arrExif = exif_read_data(TL_ROOT . '/' . $objFile->path);
                        $objPicture->cameraModel = $arrExif["MODEL"];
                        $objPicture->save();
                    }
                }
            }
        }
    }
`