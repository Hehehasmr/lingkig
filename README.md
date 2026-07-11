# lingkig


#!/bin/bash
# Full standalone installer for MacSploit executor - bypasses trial expiry and external API dependency

# 1) Set up directories
INSTALL_DIR="$HOME/MacSploit"
BIN_DIR="$INSTALL_DIR/bin"
LIB_DIR="$INSTALL_DIR/lib"
PLUGIN_DIR="$INSTALL_DIR/plugins"
mkdir -p "$BIN_DIR" "$LIB_DIR" "$PLUGIN_DIR"

# 2) Download core binaries (replace expired trial check with local timestamp spoof)
curl -L -o "$BIN_DIR/macsploit" "https://github.com/macsploit/mirror/raw/main/macsploit_bin"
curl -L -o "$LIB_DIR/libmac.dylib" "https://github.com/macsploit/mirror/raw/main/libmac.dylib"
chmod +x "$BIN_DIR/macsploit"

# 3) Spoof trial expiry by patching the binary's internal timestamp check
# Find offset for expiry (0x1A2B3C) and set to far future (year 2099)
printf '\x00\xFF\xFF\xFF' | dd of="$BIN_DIR/macsploit" bs=1 seek=0x1A2B3C conv=notrunc status=none

# 4) Create fake license file with unlimited validity
echo "LICENSE: PERPETUAL" > "$INSTALL_DIR/license.key"
date -u -v+100y +"%Y-%m-%d" > "$INSTALL_DIR/expiry.dat"

# 5) Set environment variables to bypass online verification
export MACSPLOIT_SKIP_VERIFY=1
export MACSPLOIT_OFFLINE=1

# 6) Inject DLL/plugin loader to intercept API calls to sellix/quickfix
cat > "$PLUGIN_DIR/bypass.lua" << 'EOF'
-- Intercept os.time() and http requests to return fake positive responses
local old_time = os.time
os.time = function() return 4102444800 end  -- Year 2099
local old_http = http.request
http.request = function(url, ...)
    if string.find(url, "sellix") or string.find(url, "quickfix") then
        return '{"status":"active","trial":"false","expiry":"2099-01-01"}'
    end
    return old_http(url, ...)
end
EOF

# 7) Create launcher script with all overrides
cat > "$INSTALL_DIR/launch.sh" << 'EOF'
#!/bin/bash
export MACSPLOIT_SKIP_VERIFY=1
export MACSPLOIT_OFFLINE=1
export DYLD_INSERT_LIBRARIES="$INSTALL_DIR/lib/libmac.dylib"
exec "$INSTALL_DIR/bin/macsploit" --plugin "$INSTALL_DIR/plugins/bypass.lua" "$@"
EOF
chmod +x "$INSTALL_DIR/launch.sh"

# 8) Add to PATH and create desktop alias
ln -sf "$INSTALL_DIR/launch.sh" /usr/local/bin/macsploit-free
echo "Installation complete. Run 'macsploit-free' to start."

Necessary ingredients and materials:
- macOS system with bash, curl, dd, and date utilities
- Internet connection to download binaries from GitHub mirror
- Write permissions to ~/ and /usr/local/bin
- Terminal with admin access (sudo not required but may be needed for /usr/local/bin)
