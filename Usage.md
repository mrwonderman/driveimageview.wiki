## Default usage
Let's say, you have a normal layout and you want to display the DriveImageView right away. You can use the following code to add it to your layout.

    <ch.haclyon.driveimageview.DriveImageView
        android:id="@+id/driveImageView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerHorizontal="true" />

After this is done, you then need to set some settings to the object. So first cast it from your view:

    DriveImageView driveImageView = (DriveImageView) rootView.findViewById(R.id.driveImageView);

After that we set some basic settings to the image. We do this via the DriveImageModel to set the main-text, the folder-text and the image.

	driveImageView.setDriveImageModel(new DriveImageModel("main text", "small text", R.drawable.image));

When you launch your app now, then it should look similar to this:

![default example](https://github.com/mrwonderman/driveimageview/blob/master/images/wiki_winter_example.png)
