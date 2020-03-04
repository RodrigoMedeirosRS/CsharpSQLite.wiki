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
