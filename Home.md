Welcome to the cacheloader wiki!

it tells you how to use the plugin

1. implement BaseApp and define it in AndroidManifest, and create table as below

    @Override
    public SQLiteDatabase getCacheDatabase() {
        return ContentProvider.getInstance().getWritableDatabase();
    }


    private void createTables(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE " + Cache.TABLE_CACHE + "(" + BaseColumns._ID
                + " INTEGER PRIMARY KEY," + Cache.COLUMN_CACHE_URL + " text,"
                + Cache.COLUMN_CACHE_FILE + " text," + Cache.COLUMN_CACHE_FILE_CRC + " long);");
        db.execSQL("CREATE TABLE " + Cache.TABLE_ICON + "(" + BaseColumns._ID
                + " INTEGER PRIMARY KEY," + Cache.COLUMN_ICON_URL + " text,"
                + Cache.COLUMN_ICON_DATA + " BLOB," + Cache.COLUMN_ICON_WIDTH + " float,"
                + Cache.COLUMN_ICON_HEIGHT + " float);");
    }

2. create bitmap loader

        mBitmapThread = new HandlerThread(getClass().getSimpleName() + "_bitmap_loader");
        mBitmapThread.start();
        mCacheLoader = new BitmapLoader(new LoaderConfiguration().setThread(mBitmapThread)
                .setMemoryCache(((AppGlobals) AppGlobals.getInstance()).getMemoryCache())
                .setThreadPoolSize(20));

3. load bitmap

                mCacheLoader.execute(url,
                        new LoaderOption().setWidth(imageView.getWidth())
                                .setHeight(imageView.getHeight()).setRoundPx(roundPx),
                        new Handler(Looper.getMainLooper()) {
                    @Override
                    public void handleMessage(Message msg) {
                        AsyncResult result = (AsyncResult) msg.obj;
                        if (result.result != null) {
                            imageView.setImageBitmap((Bitmap) result.result);
                        }
                    }

                }.obtainMessage());
