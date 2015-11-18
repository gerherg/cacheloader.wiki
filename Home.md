Welcome to the cacheloader wiki!

it tells you how to use the plugin

1. implement BaseApp or define it in your AndroidManifest

2. create bitmap loader

        `mBitmapThread = new HandlerThread(getClass().getSimpleName() + "_bitmap_loader");`
        `mBitmapThread.start();`
        `mCacheLoader = new BitmapLoader(new LoaderConfiguration().setThread(mBitmapThread)`
                `.setMemoryCache(((AppGlobals) AppGlobals.getInstance()).getMemoryCache())`
                `.setThreadPoolSize(20));`

3. load bitmap

        `mCacheLoader.execute(url,`
            `new LoaderOption().setWidth(imageView.getWidth())`
                    `.setHeight(imageView.getHeight()).setRoundPx(roundPx),`
            `new Handler(Looper.getMainLooper()) {`
                `@Override`
                `public void handleMessage(Message msg) {`
                    `AsyncResult result = (AsyncResult) msg.obj;`
                    `if (result.result != null) {`
                        `imageView.setImageBitmap((Bitmap) result.result);`
                    `}`
                `}`
            `}.obtainMessage());`