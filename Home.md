<!DOCTYPE html>
<!--[if IE 8]>         <html class="no-js lt-ie9"> <![endif]-->
<!--[if IE 9]>         <html class="no-js lt-ie10"> <![endif]-->
<!--[if gt IE 9]><!--> <html class="no-js"> <!--<![endif]-->
    <head>
        <meta charset="utf-8">

        <title><%= yield(:title) %> Muddles</title>

        <meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1.0">

        <!-- Icons -->
        <!-- The following icons can be replaced with your own, they are used by desktop and mobile browsers -->
        <link rel="shortcut icon" href="<%= asset_path("favicon.png") %>">
        <link rel="apple-touch-icon" href="<%= asset_path("icon57.png") %>" sizes="57x57">
        <link rel="apple-touch-icon" href="<%= asset_path("icon72.png") %>" sizes="72x72">
        <link rel="apple-touch-icon" href="<%= asset_path("icon76.png") %>" sizes="76x76">
        <link rel="apple-touch-icon" href="<%= asset_path("icon114.png") %>" sizes="114x114">
        <link rel="apple-touch-icon" href="<%= asset_path("icon120.png") %>" sizes="120x120">
        <link rel="apple-touch-icon" href="<%= asset_path("icon144.png") %>" sizes="144x144">
        <link rel="apple-touch-icon" href="<%= asset_path("icon152.png") %>" sizes="152x152">
        <link rel="apple-touch-icon" href="<%= asset_path("icon180.png") %>" sizes="180x180">
        <!-- END Icons -->

        <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track' => true %>
        <%= javascript_include_tag 'application', 'data-turbolinks-track' => true %>
        <%= csrf_meta_tags %>
    </head>
    <body>
        <div id="page-wrapper">
            <%= render "layouts/logged_in/preloader" %>
            <div id="page-container" class="sidebar-partial sidebar-visible-lg sidebar-no-animations">

                    <%= render "layouts/logged_in/sidebar" %>
                    <div id="main-container" class="dashboard-content">
                        <%= render "layouts/logged_in/header" %>
                        <div id="page-content">
                        <div class="block-full">
                            <div class="header-section block-title">
                              <div style="border-bottom:0;" class="row bs-wizard">

                                    // hien thi khi k co Custom Fields
                                    <div class="col-xs-4 bs-wizard-step complete">
                                      <div class="progress"><div class="progress-bar"></div></div>
                                      <a class="bs-wizard-dot" href="#"></a>
                                      <div class="text-center bs-wizard-stepnum">Intro</div>
                                    </div>

                                    <div class="col-xs-4 bs-wizard-step"><!-- complete -->
                                      <div class="progress"><div class="progress-bar"></div></div>
                                      <a class="bs-wizard-dot" href="#"></a>
                                      <div class="text-center bs-wizard-stepnum">Add employee</div>
                                    </div>

                                    <div class="col-xs-4 bs-wizard-step"><!-- complete -->
                                      <div class="progress"><div class="progress-bar"></div></div>
                                      <a class="bs-wizard-dot" href="#"></a>
                                      <div class="text-center bs-wizard-stepnum">Employee information</div>
                                    </div>

                                    //hien thi khi co Custom Fields
                                    <div class="col-xs-3 bs-wizard-step complete">
                                      <div class="progress"><div class="progress-bar"></div></div>
                                      <a class="bs-wizard-dot" href="#"></a>
                                      <div class="text-center bs-wizard-stepnum">Intro</div>
                                    </div>

                                    <div class="col-xs-3 bs-wizard-step"><!-- complete -->
                                      <div class="progress"><div class="progress-bar"></div></div>
                                      <a class="bs-wizard-dot" href="#"></a>
                                      <div class="text-center bs-wizard-stepnum">Add employee</div>
                                    </div>

                                    <div class="col-xs-3 bs-wizard-step"><!-- complete -->
                                      <div class="progress"><div class="progress-bar"></div></div>
                                      <a class="bs-wizard-dot" href="#"></a>
                                      <div class="text-center bs-wizard-stepnum">Employee information</div>
                                    </div>

                                    <% if current_company.custom_fields.employer.any? %>
                                        <div class="col-xs-3 bs-wizard-step"><!-- complete -->
                                          <div class="progress"><div class="progress-bar"></div></div>
                                          <a class="bs-wizard-dot" href="#"></a>
                                          <div class="text-center bs-wizard-stepnum">Custom Fields</div>
                                        </div>
                                    <% end %>
                                </div>
                            </div>
                          </div>
                            <%= yield %>
                        </div>

                    </div>
            </div>
        </div>

        <%= debug(params) if Rails.env.development? %>
        <%= render "shared/gritter_flash_messages" %>
        
        <script>
            jQuery( document).ready( function() {
                if( jQuery('#step1').length > 0 ) {
                    jQuery('div.bs-wizard .bs-wizard-step').removeClass('complete');
                    jQuery('div.bs-wizard .bs-wizard-step:nth-child(1)').addClass('complete');
                }
                if( jQuery('#step2').length > 0 ) {
                    jQuery('div.bs-wizard .bs-wizard-step').removeClass('complete');
                    jQuery('div.bs-wizard .bs-wizard-step:nth-child(1)').addClass('complete');
                    jQuery('div.bs-wizard .bs-wizard-step:nth-child(2)').addClass('complete');
                }
                if( jQuery('#step3').length > 0 ) {
                    jQuery('div.bs-wizard .bs-wizard-step').removeClass('complete');
                    jQuery('div.bs-wizard .bs-wizard-step:nth-child(1)').addClass('complete');
                    jQuery('div.bs-wizard .bs-wizard-step:nth-child(2)').addClass('complete');
                    jQuery('div.bs-wizard .bs-wizard-step:nth-child(3)').addClass('complete');
                }
                if( jQuery('#step4').length > 0 ) {
                    jQuery('div.bs-wizard .bs-wizard-step').removeClass('complete');
                    jQuery('div.bs-wizard .bs-wizard-step:nth-child(1)').addClass('complete');
                    jQuery('div.bs-wizard .bs-wizard-step:nth-child(2)').addClass('complete');
                    jQuery('div.bs-wizard .bs-wizard-step:nth-child(3)').addClass('complete');
                    jQuery('div.bs-wizard .bs-wizard-step:nth-child(4)').addClass('complete');
                }
            });
        </script>
    </body>
</html>
