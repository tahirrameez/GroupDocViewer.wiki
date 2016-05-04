# How to Expose the GroupDocs ASP.NET Document Viewer From WCF Web Service#

This article explains how to use GroupDocs.Viewer for .NET and how to expose it through a WCF Web service. The service will be exposed with two end points one for SOAP and Rest. The article also explain how to consume this web service from PHP, Documents can be converted to  2 formats(HTML, JPEG) by simply sending the file to web service. Supported file formats include: Microsoft Office, Visio, Project, as well as PDFs, image files (TIFF, JPG, BMP, GIF, TIFF, etc.) and more.

##Requirement
PHP 5.5

Visual Studio 2012 or greater.

GroupDocs .NET Viewer (installed)

## Creating WCF Web Service

Create WCF web service with two End Points, find below code to create two end points for SOAP and REST in web config,

     <system.serviceModel>
    <services>
      <service behaviorConfiguration="GDWebAPI.GDWebBehavior" name="GDWebAPI.GDWeb">
        <endpoint address="soap" binding="basicHttpBinding" contract="GDWebAPI.IGDWeb">
          <identity>
            <dns value="localhost"/>
          </identity>
        </endpoint>
        <endpoint address="rest" binding="webHttpBinding" behaviorConfiguration="restBehavior" contract="GDWebAPI.IGDWeb">
          <identity>
            <dns value="localhost"/>
          </identity>
        </endpoint>
        <endpoint address="mex" binding="mexHttpBinding" contract="IMetadataExchange"/>
      </service>
    </services>
    <behaviors>
      <serviceBehaviors>
        <behavior name="GDWebAPI.GDWebBehavior">
          <serviceMetadata httpGetEnabled="true"/>
          <serviceDebug includeExceptionDetailInFaults="false"/>
        </behavior>
      </serviceBehaviors>
      <endpointBehaviors>
        <behavior name="restBehavior">
          <webHttp/>
        </behavior>
      </endpointBehaviors>
    </behaviors>
  </system.serviceModel>   


   
 
###  Setting Up WCF Web Service 
Define the operation contract to return response in Json,

     [ServiceContract]
    public interface IGDWeb
    {
        [OperationContract]
        [WebInvoke(Method = "POST", UriTemplate = "ViewDocument", ResponseFormat = WebMessageFormat.Json)]

        ViewDocumentResponse ViewDocument(ViewDocumentParameters request);

    }

## Consuming the Web Service from PHP

