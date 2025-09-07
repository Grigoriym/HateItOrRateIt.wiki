## Release

1. `git checkout master  `                                                                                                                                                                                                          
2. `git merge dev` (merge dev into master first)
3. `git checkout -b release/v1.3.3` from master
4. Bump version and make release changes
5. `git add . && git commit -m "Release v1.3.3"`                                                                                                                                                                                  
6. `git push origin release/v1.3.3   `                                                                                                                                                                                              
7. Create PR to merge release branch into master (don't squash)
8. Once merged: `git checkout master && git pull`                                                                                                                                                                                   
9. `git tag -a v1.3.3 -m "Release v1.3.3"   `                                                                                                                                                                                       
10. `git push origin v1.3.3`
11. `git checkout dev`                                                                                                                                                                                                        
12. `git merge master` (brings release changes back to dev)
13. `git push origin dev`