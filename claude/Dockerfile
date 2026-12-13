FROM docker.io/library/archlinux:base
RUN pacman -Syu --needed --noconfirm bash curl git git-lfs neovim python3 sudo && \
chsh --shell /bin/bash root && \
useradd --create-home --user-group --shell /bin/bash user

# allow user to install system packages
COPY ./sudoers /etc/sudoers.d/pacman

USER user
WORKDIR /workspace
ENV HOME=/home/user
ENV PATH=$HOME/.local/bin:$PATH
ENV CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1
ENV CLAUDE_CONFIG_DIR=$HOME/.config/claude
ENV DISABLE_ERROR_REPORTING=1
ENV DISABLE_TELEMETRY=1
ENV DO_NOT_TRACK=1

# install claude from homepage
RUN curl -fsSL https://claude.ai/install.sh | bash && rm -rf $HOME/.claude.json $HOME/.claude $HOME/.cache/claude

# set defaults for claude
COPY ./settings.json $CLAUDE_CONFIG_DIR/
COPY ./claude.json $CLAUDE_CONFIG_DIR/.claude.json
COPY ./CLAUDE.md $CLAUDE_CONFIG_DIR/

ENTRYPOINT ["claude"]
CMD []
VOLUME /workspace
