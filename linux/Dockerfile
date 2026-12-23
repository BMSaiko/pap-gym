FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY spump/spump .
COPY linux/spump.csproj spump.csproj
RUN dotnet publish spump.csproj -c Release -o /out

FROM archlinux:latest
RUN pacman -Syu --noconfirm --needed wine ttf-dejavu && pacman -Scc --noconfirm
RUN useradd --create-home --uid 1000 spump
COPY --from=build /out /app
COPY linux/wpf.reg /app/wpf.reg
COPY spump/spump/Images/*.jpg /app/IMG/
USER spump
WORKDIR /app
ENV WINEDEBUG=-all
RUN WINEDLLOVERRIDES="mscoree=;mshtml=" wineboot --init && wine regedit /app/wpf.reg && wineserver --wait
CMD ["wine", "/app/spump.exe"]
