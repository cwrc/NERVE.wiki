## Service Base
[See source code](https://github.com/cwrc/NERVE/blob/master/NerveService/src/java/ca/sharcnet/dh/nerve/services/ServiceBase.java)
![ServiceBase flowchart](https://drive.google.com/uc?id=1X5ZRc624Joq9JHfH5g-avjV0Ep_flfpF)

All markup services (ner, dict-link, dict-all) use the ServiceBase class as an entry point.  When an [http request](https://github.com/cwrc/NERVE/wiki/XMLHttpRequest-Example) is made the 'processRequest' 