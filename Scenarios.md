Don's Dilemma

The iOS app project that Don has been brought onto as a contractor is comprised of a main repo along with 7 different application areas that are each represented by an auxiliary repo that builds a CocoaPod. The layout looks like the following:

main/

   settings/
   purchases/
   messages/
   deliveries/
   customers/
   receipts/
   accounts/


What Don needs:


1. Every time one of repos has been updated with newly merged code, Don should be informed and should be given the options automatically clean and build all the relavant repos.

2. Don should be able to a full clean-build of the project in one fell swoop.

3. Don should be able to check out all the pods as development pods so he can maximize his development/debugging experiences.

4. Don should be able to check out all of the repos with a single command.

5. Don is working on a feature, "Deliveries Outstanding" that shows how many deliveries assigned to a truck driver still need to be performed for the day. Implementing this feature requires him to make changes in the main repo, the customers CocoaPod repo, and the deliveries CocoaPod repo. The branch name for main, customers, and deliveries will all be Deliveries_Outstanding. Don needs to be able to create a multi-repo branch configuration that checkout out, updates etc the Deliveries_Outstanding branch across all three repos. Don needs to be able to change back to the master branches the main, customers, and deliveries repos at a moment's notice if someone asks him to momentarily switch gears and look into a bug that has been reported.

