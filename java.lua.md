ftplugin/java.lua
```
local lsp_status = require'lsp-status'
local cmp_nvim_lsp = require'cmp_nvim_lsp'
local jdtls = require'jdtls'
local jdtls_setup = require'jdtls.setup'
local formatter = require'formatter'

-- lsp_status.config() and cmp.setup() have been called in lsp.lua file

-- constants definition
local home = os.getenv( 'HOME' )
local vimjava = home .. '/data/vim'
local tmp = home .. '/tmp'
local javaruntimespath = os.getenv( 'JAVA_HOME' )
local googlejavaformatjar = vimjava .. '/java-format/google-java-format.jar'
local javaformatsettingsurl = vimjava .. "/java-format/eclipse-formatter.xml"
local javadebugpluginjar = vimjava .. "/vimspector/gadgets/linux/vscode-java-debug/server/com.microsoft.java.debug.plugin-*.jar"
local vscodejavatestjar = vimjava .. "/vscode-java-test/extension/server/*.jar"
local javalspsh = vimjava .. '/java_lsp.sh'
local jdtlsws = tmp .. "/.vim/jdtls/ws/"
local jdtlslog = tmp .. '/jdtls.log'


-- constructing config begin
-- ['.git', 'pom.xml', ...]
local root_dir = jdtls_setup.find_root( vim.g.rooter_patterns )

local capabilities = lsp_status.capabilities
capabilities.textDocument.completion.completionItem.snippetSupport = true
capabilities.workspace.configuration = true
capabilities = cmp_nvim_lsp.update_capabilities( capabilities )

local on_attach = function( client, bufnr )
    jdtls_setup.add_commands()
    lsp_status.on_attach( client, bufnr )

    formatter.setup{
        filetype = {
            java = {
                function()
                    return {
                        exe = 'java',
                        args = { '-jar', googlejavaformatjar, vim.api.nvim_buf_get_name( 0 )},
                        stdin = true
                    }
                end
            }
        }
    }

    vim.api.nvim_exec([[
      augroup FormatAutogroupJava
        autocmd!
        autocmd BufWritePost *.java FormatWrite
      augroup end
    ]], true)

    local function buf_set_keymap( ... ) vim.api.nvim_buf_set_keymap( bufnr, ... ) end
    local function buf_set_option( ... ) vim.api.nvim_buf_set_option( bufnr, ... ) end

    buf_set_option( 'omnifunc', 'v:lua.vim.lsp.omnifunc' )

    -- Mappings.
    local opts = { noremap=true, silent=true }

	-- from vim.lsp
    -- buf_set_keymap('n', '<Leader>la', '<Cmd>lua vim.lsp.buf.code_action()<CR>', opts)
    buf_set_keymap('n', '<Leader>lc', '<Cmd>lua vim.lsp.buf.completion()<CR>', opts)
    buf_set_keymap('n', '<Leader>ld', '<Cmd>lua vim.lsp.buf.declaration()<CR>', opts)
    buf_set_keymap('n', '<Leader>le', '<Cmd>lua vim.lsp.buf.definition()<CR>', opts)
    buf_set_keymap('n', '<Leader>lb', '<Cmd>lua vim.lsp.buf.document_symbol()<CR>', opts)
    buf_set_keymap('n', '<Leader>lh', '<Cmd>lua vim.lsp.buf.hover()<CR>', opts)
    buf_set_keymap('n', '<Leader>lp', '<cmd>lua vim.lsp.buf.implementation()<CR>', opts)
    buf_set_keymap('n', '<Leader>li', '<cmd>lua vim.lsp.buf.incoming_calls()<CR>', opts)
    buf_set_keymap('n', '<Leader>lo', '<cmd>lua vim.lsp.buf.outgoing_calls()<CR>', opts)
    buf_set_keymap('n', '<Leader>lr', '<cmd>lua vim.lsp.buf.references()<CR>', opts)
    buf_set_keymap('n', '<Leader>ln', '<cmd>lua vim.lsp.buf.rename()<CR>', opts)
    buf_set_keymap('n', '<Leader>ls', '<cmd>lua vim.lsp.buf.signature_help()<CR>', opts)
    buf_set_keymap('n', '<Leader>lt', '<cmd>lua vim.lsp.buf.type_definition()<CR>', opts)
    buf_set_keymap('n', '<Leader>lg', '<cmd>lua vim.diagnostic.open_float()<CR>', opts)
    buf_set_keymap('n', '<Leader>lk', '<cmd>lua vim.diagnostic.goto_prev()<CR>', opts)
    buf_set_keymap('n', '<Leader>lj', '<cmd>lua vim.diagnostic.goto_next()<CR>', opts)
    buf_set_keymap('n', '<Leader>lu', '<cmd>lua vim.diagnostic.setloclist()<CR>', opts)
    buf_set_keymap('n', '<Leader>lq', '<cmd>lua vim.diagnostic.setqflist()<CR>', opts)

    -- from jdtls
    buf_set_keymap("n", "<leader>la", "<Cmd>lua require'jdtls'.code_action()<CR>", opts)
    buf_set_keymap("v", "<leader>la", "<Cmd>lua require'jdtls'.code_action(true)<CR>", opts)
    buf_set_keymap("n", "<leader>lA", "<Cmd>lua require'jdtls'.code_action(false, 'refactor')<CR>", opts)
    buf_set_keymap("n", "<leader>ll", "<Cmd>lua require'jdtls'.compile(false)<CR>", opts)
    buf_set_keymap("n", "<leader>lL", "<Cmd>lua require'jdtls'.compile(true)<CR>", opts)
    buf_set_keymap("n", "<leader>lz", "<Cmd>lua require'jdtls'.organize_imports()<CR>", opts)
    buf_set_keymap("n", "<leader>lv", "<Cmd>lua require'jdtls'.extract_variable()<CR>", opts)
    buf_set_keymap("v", "<leader>lv", "<Cmd>lua require'jdtls'.extract_variable(true)<CR>", opts)
    buf_set_keymap("n", "<leader>lw", "<Cmd>lua require'jdtls'.extract_constant()<CR>", opts)
    buf_set_keymap("v", "<leader>lw", "<Cmd>lua require'jdtls'.extract_constant(true)<CR>", opts)
    buf_set_keymap("n", "<leader>lm", "<Cmd>lua require'jdtls'.extract_method()<CR>", opts)
    buf_set_keymap("v", "<leader>lm", "<Cmd>lua require'jdtls'.extract_method(true)<CR>", opts)

	-- from jdtls with vscode-java-test
    buf_set_keymap("n", "<leader>lx", "<Cmd>lua require'jdtls'.test_class()<CR>", opts)
    buf_set_keymap("n", "<leader>ly", "<Cmd>lua require'jdtls'.test_nearest_method()<CR>", opts)

    if client.server_capabilities.document_formatting then
      buf_set_keymap("n", "<Leader>lf", "<cmd>lua vim.lsp.buf.formatting()<CR>", opts)
    elseif client.server_capabilities.document_range_formatting then
      buf_set_keymap("n", "<Leader>lf", "<cmd>lua vim.lsp.buf.range_formatting()<CR>", opts)
    end

    if client.server_capabilities.document_highlight then
      vim.api.nvim_exec([[
          hi LspReferenceRead cterm=bold ctermbg=green ctermfg=black guibg=#383c44
          hi LspReferenceText cterm=bold ctermbg=green ctermfg=black guibg=#383c44
          hi LspReferenceWrite cterm=bold ctermbg=green ctermfg=black guibg=#383c44
          augroup lsp_document_highlight
              autocmd! * <buffer>
              autocmd CursorHold <buffer> lua vim.lsp.buf.document_highlight()
              autocmd CursorMoved <buffer> lua vim.lsp.buf.clear_references()
          augroup END
      ]], false)
    end
end

local workspace_folder = jdtlsws .. vim.fn.fnamemodify( root_dir, ":p:h:t" )

local settings = {
    [ 'java.format.settings.url' ] = javaformatsettingsurl,
    [ 'java.format.settings.profile' ] = "Eclipse",
    java = {
        signatureHelp = { enabled = true };
        sources = {
            organizeImports = {
                starThreshold = 9999;
                staticStarThreshold = 9999;
            };
        };
        codeGeneration = {
            toString = {
                template = "${object.className}{${member.name()}=${member.value}, ${otherMembers}}"
            }
        };
        configuration = {
            runtimes = {
                {
                    name = "JavaSE-11",
                    path = javaruntimespath,
                },
            }
        };
    };
}

local on_init = function( client, _ )
    client.notify( 'workspace/didChangeConfiguration', { settings = settings })
end

local bundles = {
    vim.fn.glob( javadebugpluginjar )
};

vim.list_extend( bundles, vim.split( vim.fn.glob( vscodejavatestjar ), "\n" ))

local extendedClientCapabilities = jdtls.extendedClientCapabilities
extendedClientCapabilities.resolveAdditionalTextEditsSupport = true

local init_options = {
  bundles = bundles;
  extendedClientCapabilities = extendedClientCapabilities;
}

local config = {
    flags = {
        allow_incremental_sync = true,
        server_side_fuzzy_completion = true,
    },
    root_dir = root_dir,
    capabilities = capabilities,
    on_attach = on_attach,
    cmd = { javalspsh, workspace_folder },
    settings = settings,
    on_init = on_init,
    init_options = init_options,
}
-- constructing config end

-- log the config
local f = io.open( jdtlslog, 'a+' )
f:write( vim.inspect( config ), '\n\n' )
f:close()

-- start jdtls
jdtls.start_or_attach( config )
```