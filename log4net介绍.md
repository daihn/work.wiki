App.config
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="log4net" type="log4net.Config.Log4NetConfigurationSectionHandler, log4net" />
  </configSections>
  <log4net>
    <appender name="RollingFileAppender" type="log4net.Appender.RollingFileAppender">
      <file value="Tool.log" />
      <appendToFile value="true" />
      <encoding value="utf-8" />
      <rollingStyle value="Size" />
      
      <maxSizeRollBackups value="-1" />
      <maximumFileSize value="10MB" />
      <layout type="log4net.Layout.PatternLayout">
        <conversionPattern value="[%date] %message%newline" />
      </layout>
    </appender>
    <root>
      <level value="INFO" />
      <appender-ref ref="RollingFileAppender" />
    </root>
  </log4net>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5"/>
  </startup>
</configuration>

更改log4net输出路径：
<pre>
public void UpdateFolder(string folder)
        {
            var storedPath = LogManager.GetRepository();
            var appenders = storedPath.GetAppenders();

            var targetFolder = appenders.First(m => m.Name.Equals(Constants.LabelRollingFileAppender)) as RollingFileAppender; 
            targetFolder.File = folder;
            targetFolder.ActivateOptions();
        }
</pre>


