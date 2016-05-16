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