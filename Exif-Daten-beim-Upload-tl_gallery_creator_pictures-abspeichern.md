#### Feld anlegen in tl_gallery_creator_pictures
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
     $GLOBALS['TL_HOOKS']['galleryCreatorImagePostInsert'][] = array('MCupic\GalleryCreator\GalleryCreatorHooks', 'postInsert');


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

Damit **nach dem Aufrufen des Install-Tools** in tl_gallery_creator pictures ein neues Feld generiert wird, schreiben Sie folgenden Code in die tl_gallery_creator_pictures.php:

`


        <?php
        $GLOBALS['TL_DCA']['tl_gallery_creator_pictures']['fields']['cameraModel'] = array(
            'label'            => &$GLOBALS['TL_LANG']['tl_gallery_creator_pictures']['cameraModel'],
            'exclude'          => true,
            'inputType'        => 'text',
            'eval'             => array('tl_class' => 'clr'),
            'sql'              => "varchar(64) NOT NULL default ''",
        );



`

Im Template kommen Sie nun über folgenden Aufruf an die Information heran:
`

      <div class="camera-model"><?= $Picture['cameraModel'] ?></div>

`
