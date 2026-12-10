FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG TARGETARCH
WORKDIR /src
COPY [".editorconfig", "./"]
COPY ["src/Equinox.Domain.Core/Equinox.Domain.Core.csproj", "src/Equinox.Domain.Core/"]
COPY ["src/Equinox.Infra.CrossCutting.Bus/Equinox.Infra.CrossCutting.Bus.csproj", "src/Equinox.Infra.CrossCutting.Bus/"]
COPY ["src/Equinox.Domain/Equinox.Domain.csproj", "src/Equinox.Domain/"]
COPY ["src/Equinox.Infra.CrossCutting.Identity/Equinox.Infra.CrossCutting.Identity.csproj", "src/Equinox.Infra.CrossCutting.Identity/"]
COPY ["src/Equinox.Infra.Data/Equinox.Infra.Data.csproj", "src/Equinox.Infra.Data/"]
COPY ["src/Equinox.Application/Equinox.Application.csproj", "src/Equinox.Application/"]
COPY ["src/Equinox.Infra.CrossCutting.IoC/Equinox.Infra.CrossCutting.IoC.csproj", "src/Equinox.Infra.CrossCutting.IoC/"]
COPY ["src/Equinox.UI.Web/Equinox.UI.Web.csproj", "src/Equinox.UI.Web/"]
RUN dotnet restore "src/Equinox.UI.Web/Equinox.UI.Web.csproj" -a $TARGETARCH
COPY src/ src/
RUN dotnet publish "src/Equinox.UI.Web/Equinox.UI.Web.csproj" -c Release -a $TARGETARCH --no-restore -o /app/publish /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
EXPOSE 8080
USER root
RUN mkdir /data && chown $APP_UID /data
USER $APP_UID
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "Equinox.UI.Web.dll"]
