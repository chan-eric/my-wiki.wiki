
wsimport -clientjar partyacctrel_wsdl.jar PartyAcctRelSoapHttp.wsdl -b bindings-default.xjc

wsimport -clientjar billpay_wsdl.jar PmtXferSetupSoapHttp.wsdl -b bindings-default.xjc

mvn install:install-file  -Dfile=C:\Users\319881652\dev\projects\tokenizationservice\ricki_web_wsdl.jar -DgroupId=com.rbc.cy00.ricki_ws -DartifactId=ricki -Dversion=1.0 -Dpackaging=jar

mvn install:install-file -Dfile=partyacctrel_wsdl.jar -DgroupId=com.rbc.fg.services.ifx.partyacctrel -DartifactId=partyacctrel Dversion=1.0 -Dpackaging=jar

mvn -U dependency:resolve

mvn spring-boot:run