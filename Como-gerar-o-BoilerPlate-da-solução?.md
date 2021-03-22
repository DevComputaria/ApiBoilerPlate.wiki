## Exportando os projetos

Realize o clone do repositorio.

Abra a solução do `ApiBoilerPlate` no Visual Studio

Com a solução aberta, selecione a opção de exportar template de projeto.

![image](https://user-images.githubusercontent.com/135553/112065820-1c135c80-8b44-11eb-9922-d1e7936504c7.png)

Será exibido o wizard de exportação de template.
1) Selecione a opção de `Project template`
2) Selecione na caixa de seleção, qual o projeto deverá ser exportado para que você inclua no template.

Após escolher clique para continuar...


![image](https://user-images.githubusercontent.com/135553/112066060-78767c00-8b44-11eb-9ad9-a1569c7335db.png)


Na tela a seguir, selecione qual o Nome, descrição, imagem de icone e imagem de preview desejados para o tempplate deste projeto. 

**Lembre-se de desmarcar a opção "Automatically import the template into Visual Studio"** (Como destacado na imagem)

![image](https://user-images.githubusercontent.com/135553/112066481-2da93400-8b45-11eb-903e-9a3dcef23dfc.png)

Ao clicar para finalizar o seu projeto será exportado em `.ZIP` para a sua pasta de templates exportados.

:exclamation:**Importante!!!**

Repita o processo acima para cada um dos projetos da sua solução!


....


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

