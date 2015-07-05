# Execute Tasks asynchonous
Sometimes, you have to execute a task asynchonous, for example if a operation, which needs many times, blocks the application.

If you have task, for example write a big file, you can do this asynchronous.

DefaultBackendEngine defaultBackendEngine = new DefaultBackendEngine();
defaultBackendEngine.getTaskManager().executeAsyncTask(new AsyncTask() {
   @Override
   public void doInBackground(Object... objects) {
     //e.q. some file operation
   }

   @Override
   public void onComplete(Map<String, Object> result) {
     //this method will be called after executation
   }
});


