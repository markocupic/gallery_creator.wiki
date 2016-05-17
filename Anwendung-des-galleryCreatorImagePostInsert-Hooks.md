Mit dem galleryCreatorImagePostInsert kann benutzerspezifische Funktionalität beim Upload eines jeden Bildes zum gallery_creator Modul hinzugefügt werden. Im folgenden Beispiel wird gezeigt, wie Exif-Bildinformation mittels Hook in die Datenbank gespeichert werden kann. Dazu legen Sie ein kleines Modul an, erstellen ein weiteres Feld in tl_gallery_creator_pictures und legen die Hook-Klasse an. Falls Sie das Beispiel direkt herunterladen möchten, hier geht es zum [Download](https://github.com/markocupic/gallery_creator_post_insert_hook.git).

#### Anlegen der Verzeichnisstruktur
Legen Sie ein in system/modules ein neues Verzeichnis an z.B. gallery_creator_post_insert_hook. Darin packen Sie folgende Verzeichnisstruktur:


![Verzeichnisstruktur](https://github.com/markocupic/gallery_creator/blob/master/docs/images/ordnerstruktur_imagePostInsert-Hook.jpg)

***



#### config.php
In die config.php schreiben Sie folgenden Code, um den Hook zu aktivieren.

`


     <?php
     $GLOBALS['TL_HOOKS']['galleryCreatorImagePostInsert'][] = array('GalleryCreator\GalleryCreatorHooks', 'postInsert');


`

    



#### Die Hook-Klasse anlegen
In die GalleryCreatorHooks.php kommt folgender Code:

`

            
        <?php
        namespace MCupic\GalleryCreator;
        
        
        class GalleryCreatorHooks
        {
        
            /**
             * galleryCreatorImagePostInsert-Hook
             * Save camera-model from exif-image-data to tl_gallery_creator_pictures.cameraModel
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
                            // Save camera-model from exif-image-data to tl_gallery_creator_pictures.cameraModel
                            $objPicture->cameraModel = $arrExif["Model"];
                            $objPicture->save();
                        }
                    }
                }
            }
        }
        
        
        
`
####Neues Feld in der Tabelle tl_gallery_creator anlegen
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

####Sprachdateien
In das languages Verzeichnis legen Sie die gewünschten Sprachpakete

####Autoload Creator laufen lassen
Damit die neu angelegte Klasse vom Contao System auch gefunden wird, muss im BE noch der Autolaod Creator für das neu angelegte Modul durchlaufen werden.

####Aufruf des neuen Inhalts im Template
Im Template kommen Sie nun über folgenden Aufruf an die Information heran:
`

      <div class="camera-model"><?= $Picture['cameraModel'] ?></div>

`

