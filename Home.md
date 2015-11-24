Welcome to the sivic wiki!

SIVIC Development with GIT.

1.  clone repo and checkout develop branch: 
`git clone git@github.com:SIVICLab/sivic.git`
`git checkout develop`

2.  create a feature branch, by convention feature/feature_name: 
`git checkout -b feature/feature_name`

3.  After committing changes to your local feature branch, push the new branch to the remote: 
`git push -u origin feature/feature_name`



----------------------
Testing:
checkout test cases from UCSF Radiology SVN repo (`URL: https://intrarad.ucsf.edu/svn/rad_software/surbeck/brain/sivic/trunk/test_data`) nto the root of your git clone:

`cd sivic`
`svn co  https://intrarad.ucsf.edu/svn/rad_software/surbeck/brain/sivic/trunk/test_data test_data`

