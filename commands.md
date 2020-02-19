   1  cd /c/training
    2  mkdir repo1
    3  cd repo1
    4  ls -la
    5  git init
    6  ls -la
    7  git init
    8  ls -la
    9  git status
   10  echo "Starting with GIT" >> training.txt
   11  ll
   12  git status
   13  git add training.txt
   14  git status
   15  git config --global user.name "shoeb"
   16  git config --global user.email "mohdshoebuddin.siddiqui@vodafone.com"
   17  git commit -m "first comment"
   18  git status
   19  git log --oneline
   20  git log -p
   21  vi training.txt
   22  git status
   23  git add --all
   24  git status
   25  git log -p
   26  q
   27  ll
   28  git mv training.txt trainging-voda.txt
   29  ll
   30  git status
   31  git branch
   32  git branch new-project
   33  git branch
   34  git switch new-project
   35  ll
   36  cat trainging-voda.txt
   37  git switch master
   38  ll
   39  cat trainging-voda.txt
   40  git switch
   41  git switch new-project
   42  ll
   43  git log --online
   44  git log --oneline
   45  echo "recruse merge demo" >> training-voda.txt
   46  commit -am 6
   47  git commit -am 6
   48  git switch master
   49  merge new-feature
   50  git merge new-feature
   51  ll
   52  switch
   53  git switch new-project
   54  ll
   55  echo "merge" >> new-file.txt
   56  ll
   57  cat new-file.txt
   58  git switch master
   59  git merge new-project
   60  ll
   61  git log --oneline
   62  echo "demo-1" training-voda.txt
   63  ll
   64  cat trainging-voda.txt
   65  cat training-voda.txt
   66  echo "conlifct 1" training-voda.txt
   67  cat training-voda.txt
   68  git echo "conflicts -1" training-voda.txt
   69  git echo "conflicts -1" >> training-voda.txt
   70  echo "conflicts -1" >> training-voda.txt
   71  cat training-voda.txt
   72  git switch new-project
   73  ll
   74  echo "conflicts-2" >> training-voda.txt
   75  cat training-voda.txt
   76  git switch master
   77  git merge new-project
   78  histroy
   79  history
   80  git status
   81  ll
   82  cat new-file.txt
   83  echo "revert" >> new-file.txt
   84  git commit 12
   85  git commit -am "12"
   86  git status
   87  git add "new-file.txt"
   88  git status
   89  git add training-voda.txt
   90  git stuts
   91  git status
   92  git logonline
   93  git log oneline
   94  git log --oneline
   95  ll
   96  git switch new-project
   97  ll
   98  git log --oneline
   99  history
  100  history | grep -i commit
  101  git log --oneline
  102  git switch master
  103  vi new-file.txt
  104  git commit -am 11
  105  git log --oneline
  106  git switch new-project
  107  ll
  108  ll
  109  ll
  110  git switch master
  111  git merge new-project
  112  LL
  113  LL
  114  ll
  115  git switch new-project
  116  ll
  117  git merge master
  118  ll
  119  ll
  120  echo "stach demo" >> new-file.txt
  121  cat new-file.txt
  122  git status
  123  git commit -am "stach12"
  124  git status
  125  git stach pop
  126  git stash pop
  127  git stash
  128  echo "git stash pop demo" >> new-file.txt
  129  git stash
  130  cat new-file.txt
  131  git commit -am "stash pop13"
  132  git stash pop
  133  ll
  134  cat new-file.txt
  135  git status
  136  git add new-file.txt
  137  git status
  138  cat new-file.txt
  139  git switch mas
  140  git switch master
  141  git merge new-project
  142  ll
  143  cat new-file.txt
  144  git switch master
  145  git commit -am "stash"
  146  git switch master
  147  git merge new-project
  148  git commit -am "merge"
  149  git tag
  150  git status
  151  git tag ms-1.0
  152  git status
  153  tag
  154  git tag
  155  git switch ms-1.0
  156  git checkout ms-1.0
  157  git branch
  158  echo "tag demo" >> new-file.txt
  159  git commit -am "commit 18"
  160  git branch
  161  cat new-file.txt
  162  git log --oneline
  163  git switch 0815874
  164  git branch fortagdemo 0815874
  165  git switch fortagdemo
  166  git branch
  167  git switch master
  168  git merge fortagdemo
  169  git branch
  170  history
  171  mvn --version
  172  mvn --version
  173  mvn --version
  174  mvn --version
  175  mvn --version
  176  mvn --version
  177  mvn archetype:generate -DgroupId=com.mkyong.core.utils -DartifactId=dateUtils -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
  178  ll
  179  cd dateUtils
  180  ll
  181  cat pom.xml
  182  git init
  183  git init
  184  git status
  185  git remote add origin https://github.com/shoeb04/dateUtils
  186  git pull origin
  187  git remote -v
  188  git pull origin master
  189  ll
  190  git status
  191  git add -all
  192  git add -all
  193  git add --all
  194  git status
  195  git commit -m "adding base code"
  196  git push origin master
  197  git branch
  198  git branch UpdateGroupID
  199  git branch
  200  switch UpdatgroupID
  201  git switch UpdatgroupID
  202  git switch UpdateGroupID UpdateGroupID
  203  git switch UpdateGroupID
  204  ll
  205  git remote -r
  206  vi pom.xml
  207  git push origin UpdateGroupID
  208  vi pom.xml
  209  git push origin UpdateGroupID
  210  vi pom.xml
  211  git commit -m "change in Pom"
  212  git commit -am "change in Pom"
  213  git push origin UpdateGroupID
  214  git status
  215  mvn validate
  216  mvn compile
  217  ll
  218  git status
  219  vi .gitignore
  220  git status
  221  cd target/
  222  ll
  223  mvn test-compile
  224  ll
  225  cd ..
  226  mvn test-compile
  227  mvn --version
  228  export JAVA_HOME=C:\Program Files\Java\jdk1.8.0_241
  229  export JAVA_HOME="C:\Program Files\Java\jdk1.8.0_241"
  230  mvn test-compile
  231  mvn test-compile
 171  mvn --version
  172  mvn --version
  173  mvn --version
  174  mvn --version
  175  mvn --version
  176  mvn --version
  177  mvn archetype:generate -DgroupId=com.mkyong.core.utils -DartifactId=dateUtils -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
  178  ll
  179  cd dateUtils
  180  ll
  181  cat pom.xml
  182  git init
  183  git init
  184  git status
  185  git remote add origin https://github.com/shoeb04/dateUtils
  186  git pull origin
  187  git remote -v
  188  git pull origin master
  189  ll
  190  git status
  191  git add -all
  192  git add -all
  193  git add --all
  194  git status
  195  git commit -m "adding base code"
  196  git push origin master
  197  git branch
  198  git branch UpdateGroupID
  199  git branch
  200  switch UpdatgroupID
  201  git switch UpdatgroupID
  202  git switch UpdateGroupID UpdateGroupID
  203  git switch UpdateGroupID
  204  ll
  205  git remote -r
  206  vi pom.xml
  207  git push origin UpdateGroupID
  208  vi pom.xml
  209  git push origin UpdateGroupID
  210  vi pom.xml
  211  git commit -m "change in Pom"
  212  git commit -am "change in Pom"
  213  git push origin UpdateGroupID
  214  git status
  215  mvn validate
  216  mvn compile
  217  ll
  218  git status
  219  vi .gitignore
  220  git status
  221  cd target/
  222  ll
  223  mvn test-compile
  224  ll
  225  cd ..
  226  mvn test-compile
  227  mvn --version
  228  export JAVA_HOME=C:\Program Files\Java\jdk1.8.0_241
  229  export JAVA_HOME="C:\Program Files\Java\jdk1.8.0_241"
  230  mvn test-compile
  231  mvn test-compile
  232  history
  233  mvn package
  234  mvn install
  235  mvn deploy -Dregistry=https://maven.pkg.github.com/shoeb04 -Dtoken=259241c2297c7b5a3d3f0a1a3a4a750cc8f36fe4
  236  mvn deploy
  237  mvn deploy
  238  mvn deploy
  239  git commit -am "updated"
  240  git status
  241  ll
  242  git push UpdateGroupID
  243  switch
  244  git switch master
  245  git push UpdateGroupID
  246  git switch master
  247  git push origin UpdateGroupID
  248  mvn clean install sonar:sonar

