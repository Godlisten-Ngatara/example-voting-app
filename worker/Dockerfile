# ---- Stage 1: build ----
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build

WORKDIR /source

# Restore NuGet packages first so this layer is cached until the .csproj changes
COPY Worker.csproj .
RUN dotnet restore

# Copy the rest of the source and publish a Release build
COPY . .
RUN dotnet publish -c Release -o /app --no-restore

# ---- Stage 2: runtime ----
FROM mcr.microsoft.com/dotnet/runtime:10.0

WORKDIR /app

COPY --from=build /app .

# Run as the unprivileged "app" user that ships with the .NET images (uid 1654)
USER $APP_UID

ENTRYPOINT ["dotnet", "Worker.dll"]
