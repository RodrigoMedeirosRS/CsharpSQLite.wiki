## With MonoTouch, I get the error: "Method not found"

Make sure you're not "linking" your code. Linking removes code that you don't call directly. Either switch the project to "Link SDKs only" or use the [Preserve] attribute.

Because sqlite-net uses reflection, the MT linker doesn't recognize that it needs various properties. It then strips those properties off of the class.

## SavePoint is not valid, and should be the result of a call to SaveTransactionPoint

I am using following code:

     database.RunInTransaction(() =>
          {
                    if (dbVersion < DatabaseConstants.DATABASE_VERSION)
                    {
                        OnUpgrade();
                     }
            });
                database.Commit();        
            }


      public void onUpgrade(){
         //inserting list of person
         database.RunInTransaction(() =>
                {
                    //insert(TableNamePerson,PersonData)
                  });
         database.Commit();

        
             database.RunInTransaction(() =>
                {
                  //insert(TableNameContacts,ContactData)
               });
               database.Commit();        
            }

}

While using nested transactions, I am getting following exception:

savePoint is not valid, and should be the result of a call to SaveTransactionPoint