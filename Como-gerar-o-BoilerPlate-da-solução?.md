## Exportando os projetos

## Unificando template da Solução

Criar na pasta raiz o arquivo de configuração de template para unificar os projetos da solução.

Exemplo arquivo de configuração:

`ApiBoilerPlate.vstemplate`

```xml
<VSTemplate Version="3.0.0" xmlns="http://schemas.microsoft.com/developer/vstemplate/2005" Type="ProjectGroup">
  <TemplateData>
    <Name>API.Boilerplate - DevComputaria</Name>
    <Description>Template de API</Description>
    <ProjectType>CSharp</ProjectType>
    <CreateNewFolder>true</CreateNewFolder>
    <DefaultName>API.Boilerplate</DefaultName>
    <ProvideDefaultName>true</ProvideDefaultName>
    <LocationField>Enabled</LocationField>
    <EnableLocationBrowseButton>true</EnableLocationBrowseButton>
    <CreateInPlace>true</CreateInPlace>
    <Icon>__TemplateIcon.ico</Icon>
  </TemplateData>
  <TemplateContent>
	  <ProjectCollection>
		<SolutionFolder Name="$projectname$.Api">
			<ProjectTemplateLink ProjectName="$projectname$.Api">
			  API.Boilerplate.Api\MyTemplate.vstemplate
			</ProjectTemplateLink>
		</SolutionFolder>
		<SolutionFolder Name="$projectname$.Domain">
			<ProjectTemplateLink ProjectName="$projectname$.Domain">
			  API.Boilerplate.Domain\MyTemplate.vstemplate
			</ProjectTemplateLink>
		</SolutionFolder>
		<SolutionFolder Name="$projectname$.Infra">
			<ProjectTemplateLink ProjectName="$projectname$.Infra">
			  API.Boilerplate.Infra\MyTemplate.vstemplate
			</ProjectTemplateLink>
		</SolutionFolder>
		<ProjectTemplateLink ProjectName="$projectname$.Shared">
			 API.Boilerplate.Shared\MyTemplate.vstemplate
		</ProjectTemplateLink>
	  </ProjectCollection>
  </TemplateContent>
</VSTemplate>
```

