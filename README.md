# PhotoCraft Android APK

PhotoCraft is a dark, blue-accented Android photo editor starter project.

## Included in v1
- Import a photo from the device
- Rotate and centered square crop
- Brightness, contrast and saturation controls
- Grayscale, vintage, warm filters
- Blur control
- Text and emoji sticker overlay
- Reset and export as PNG

## Important limitations
This first build does not include AI background removal, AI upscaling, layers, precision freeform crop, or cloud storage. Those require additional implementation and, for AI features, a suitable service/API.

## Build the APK with GitHub Actions (phone-friendly)
1. Create a new GitHub repository named `PhotoCraft`.
2. Upload the contents of this project into the repository (including the hidden `.github` folder).
3. Open the repository's **Actions** tab.
4. Select **Build PhotoCraft APK** and tap **Run workflow**. You can also let it run automatically after pushing to `main`.
5. When the workflow finishes successfully, open its run, scroll to **Artifacts**, and download `PhotoCraft-debug-APK`.
6. Extract the downloaded ZIP and install `app-debug.apk` on your Android phone. Android may ask you to allow installation from that browser/file manager.

## Notes
- This is a debug APK for personal testing, not a Play Store release.
- Keep your GitHub repository private if you prefer not to publish the source.
- GitHub Actions usage is subject to your account's current limits.
