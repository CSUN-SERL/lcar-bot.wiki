# Machine Vision Process
![Detection Cycle](http://i.imgur.com/ycG97wW.png)

## Static Testing Flow Chart
![Static Testing](http://i.imgur.com/Mulo3tt.png)

## Classification Testing Flow Chart
![Classification Testing](http://i.imgur.com/e754laq.png)


## Tuning Object Detection

    void ObjectCategorize(cv::Mat image) {
        if (!image.empty()) {
            vector <double> weights;
            vector <Rect> detected_objects;
            vector <Rect> door_objects;
            vector <double> door_weights;
            hog_.detectMultiScale(
                    image,
                    detected_objects
                    ,weights
                    ,0.8       // hit threshold
                    ,Size(8,8) // step size
                    ,Size(8,8) // padding
                    ,1.1       // scale factor
                    ,2         // final threshold
                    ,false     // use mean shift grouping?
                    );
